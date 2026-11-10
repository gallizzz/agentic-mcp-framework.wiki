# Integrazione MCP e Schema Enforcement

Questa pagina descrive come il framework fa comunicare l'orchestrazione stocastica (*LangGraph*) con il servizio deterministico di verifica, usando **MCP (Model Context Protocol)** come trasporto su `stdio` e modelli **Pydantic** per lo *schema enforcement* a runtime. Per aggiungere un dominio nuovo vedi [Nuovo Caso di Studio](Nuovo-Caso-di-Studio).

---

## 1. Mappa dei Protocolli

L'architettura separa l'orchestrazione *in-process* dai servizi *out-of-process*. Il core comunica con **un solo** server MCP, quello del caso di studio, che al suo interno contiene il framework di enforcement e parla con AsmetaS via REST:

```mermaid
flowchart TD
    subgraph Cloud["External API Layer"]
        GeminiAPI["Google Gemini API"]
    end

    subgraph Host["LangGraph Host (core/, in-process)"]
        Planner["PlannerNode (LLM)"]
        Gate["FormalGateNode (Formal Guard)"]

        Planner -->|"1. Azione candidata"| Gate
        Gate -->|"2. Decisione o esito della lettura"| Planner
    end

    Planner <-->|"HTTPS / REST"| GeminiAPI

    subgraph MCPServer["Server MCP del caso di studio (subprocess stdio)"]
        Facade["enforcement/mcp_facade.py<br/>get_system_state, get_plan_status, submit_plan"]
        Gateway["enforcement/gateway.py<br/>enforcer, preview, commit, ACK"]
        Facade --> Gateway
    end

    Gate <-->|"MCP via stdio (sessione persistente)"| Facade

    subgraph BackendRuntime["Java Backend"]
        AsmetaSServer["AsmetaS Web Service"]
    end

    Gateway <-->|"HTTP / REST"| AsmetaSServer
```

Il server è definito in `core/agent_graph.py` (`_build_mcp_config`) e collegato tramite `MultiServerMCPClient` di `langchain-mcp-adapters`:
* il comando è `UseCaseConfig.mcp_server_command` del caso di studio attivo;
* l'indirizzo di AsmetaS arriva al server dalla variabile `ASMETAS_URL`, passata esplicitamente nell'ambiente del sottoprocesso;
* la sessione MCP è **una sola e persistente** (`client.session(...)`), non un nuovo processo a ogni chiamata, perché il server tiene in memoria il sistema live e lo stato dell'enforcement.


---

## 2. Come Funziona l'Integrazione MCP

MCP è il protocollo standardizzato di comunicazione **Agent-to-Tool**. L'infrastruttura si articola su tre livelli:

1. **Trasporto (JSON-RPC 2.0 su `stdio`)**: il server MCP è un sottoprocesso isolato. Se la sua inizializzazione fallisce (AsmetaS offline, modello non caricabile) il processo termina e la chat non parte.
2. **Messaggistica (protocollo MCP)**: i tool vengono scoperti con `tools/list` e invocati con `tools/call`. L'**annotazione MCP** `readOnlyHint` indica al Formal Gate quali tool sono di sola lettura.
3. **Schema Enforcement (Pydantic)**: i parametri di `submit_plan` sono descritti da modelli Pydantic che MCP espone all'LLM come JSON Schema, e il server li riconvalida in ingresso.

I tre tool esposti, generici e identici per ogni caso di studio, sono descritti nella sezione 3.

---

## 3. Il Server MCP del Caso di Studio


Per ogni caso di studio esiste **un solo server MCP**, eseguito come sottoprocesso isolato con comunicazione via standard input/output (`stdio`). Non c'è più un server separato per AsmetaS né uno per l'ambiente: il server del caso di studio contiene il framework di enforcement, che parla direttamente con AsmetaS-web-service via REST.

```text
use_cases/
└── pillbox/
    ├── config.py          # UseCaseConfig (comando del server, passi per turno, istruzioni al Planner)
    ├── mcp_server.py      # Chiama enforcement.bootstrap.run_mcp_server(binding, enforcement.json)
    ├── binding.py         # ModelBinding: traduzione da/verso gli I/O degli ASM
    ├── enforcement.json   # Modelli da caricare e parametri fidati
    ├── run_scenario.py    # Esperimenti senza LLM (facoltativo)
    └── scenarios/         # Piani JSON (M1, M2-A, M2-B, M2-C)
```

Il server è sottile: `enforcement/mcp_facade.py` espone tre tool generici, uguali per ogni caso di studio, senza passi ASM, regole di dominio o logica di commit.

| Tool | Parametri | Read-only | Descrizione |
| :--- | :--- | :---: | :--- |
| `get_system_state` | Nessuno | ✅ (`readOnlyHint`) | Stato e versione correnti del sistema gestito, letti dal modello ASM live. Il contenuto è il `summary` del binding del caso di studio (per il pillbox: versione, `medication`, orari, ultimi comandi). |
| `get_plan_status` | `request_id: str` | ✅ (`readOnlyHint`) | Esito di un piano già inviato, senza rieseguirlo. |
| `submit_plan` | `submission: Plan` | ❌ | Unico tool attuativo. Verifica il piano con gli ASM, esegue al massimo la **prima** azione (originale o corretta) e restituisce la decisione. |

`Plan` è `{request_id, expected_version, actions[], goals?}`; ogni azione è `{kind, parameters}`. La descrizione di `submit_plan` è composta: la parte comune (campi del piano, regola «si applica solo la prima azione») è del framework, la parte di dominio (azioni ammesse, parametri, `goals`) la fornisce `ModelBinding.plan_description()`. Quando una decisione ha un motivo, il risultato include `reason_explanation`, preso da `ModelBinding.reason_glossary()`. Le azioni successive alla prima servono a verificare il piano: per eseguirle l'agente rilegge lo stato e le reinvia con la nuova versione. Il nome del parametro `submission` e quelli dei tool sono fissati in `enforcement/contracts.py` (`SUBMIT_TOOL`, `SUBMIT_ARGUMENT`, `STATE_TOOL`).

Il tool di lettura è l'unico a saltare il Formal Gate: il gate lo riconosce dall'annotazione MCP `readOnlyHint=True`.

### 3.1 Caricamento dei modelli (`enforcement/deploy.py`)
Prima di servire richieste, il server carica su AsmetaS i modelli e le librerie elencati nella sezione `asmeta` di `enforcement.json`:
* **servizio senza sessioni attive**: carica tutti i file, sostituendo quelli omonimi;
* **servizio con sessioni attive**: carica solo i file mancanti, con un avviso per quelli esistenti;
* alla fine verifica che il servizio conservi tutti i file, altrimenti l'avvio fallisce.

Le librerie (`StandardLibrary.asm`) finiscono nella cartella dei modelli del servizio, perché i modelli le importano dalla propria cartella (`import StandardLibrary`).

---

## 4. Avvio e Fail-Fast

Poiché la sicurezza delle azioni dipende dalla barriera formale, il sistema non può operare senza il guardiano attivo:

```mermaid
sequenceDiagram
    autonumber
    actor Utente
    participant Agent as core/agent_graph.py
    participant Server as Server MCP del caso di studio
    participant AsmetaS as AsmetaS-web-service (porta 8080)

    Utente->>Agent: Avvio (python core/agent_graph.py o docker)
    Agent->>Agent: load_use_case(USE_CASE)
    alt USE_CASE non definito, caso assente o non valido
        Agent->>Utente: errore di inizializzazione, uscita (exit 1)
    end
    Agent->>Server: Spawn subprocess stdio

    rect rgb(30, 41, 59)
        note over Server, AsmetaS: Caricamento modelli e inizializzazione del gateway
        Server->>AsmetaS: POST /upload-model, POST /start, PUT /step
        alt AsmetaS offline o modello non caricabile
            AsmetaS--xServer: Errore
            Server--xAgent: Il processo termina, pipe chiusa
            Agent->>Utente: errore di sessione, uscita (exit 1)
            note over Agent, Utente: LA CHAT NON PARTE (FAIL-FAST)
        else Gateway inizializzato
            Agent->>Server: list_tools (submit_plan, get_system_state)
            Agent->>Server: get_system_state
            Server-->>Agent: Stato del sistema
            Agent->>Utente: Prompt interattivo "You:"
        end
    end
```

L'agente mantiene **una sola sessione MCP persistente** con il server per tutta la chat, perché il server tiene in memoria il sistema live e lo stato dell'enforcement. Prima di aprire la chat verifica che `submit_plan` esista e che `get_system_state` sia dichiarato di sola lettura e risponda con uno stato valido.

> [!CAUTION]
> Se l'handshake fallisce all'avvio, il framework deve effettuare un **Fail-Fast** interrompendo il processo prima del ciclo di ricezione dell'input utente.

---

## 5. Flusso di Esecuzione

1. **Inizializzazione e discovery** (`enforcement_session`):
   - l'agente avvia il server MCP e carica i suoi tool;
   - il server, prima di servire, carica i modelli su AsmetaS e inizializza il gateway;
   - l'agente verifica che `submit_plan` esista e che `get_system_state` sia di sola lettura, quindi lo invoca come *health check*. Una risposta vuota, non JSON o con stato `recovery_required` blocca l'avvio.
2. **Intercettazione a runtime**:
   - il Planner propone una tool call;
   - se il tool è read-only il Formal Gate lo esegue direttamente (`BYPASS`); se è `submit_plan` assegna un `request_id` nuovo e lo invia al server; qualsiasi altro tool termina il turno con `ERROR`.
3. **Verifica ed esecuzione nel server**: il gateway interroga lo scheduler ASM, simula l'eventuale correzione su un gemello, esegue il comando sul live e verifica l'ACK (vedi [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)).
4. **Ritorno al Planner**: la decisione (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`) diventa così com'è il verdetto del gate e un `ToolMessage` con il motivo e le azioni ancora da eseguire.


---

## 6. Contratti di Validazione Pydantic

I tipi condivisi stanno in `enforcement/contracts.py`. Il piano inviato dal Planner è:

```python
class Action(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    kind: str
    parameters: dict[str, Any]

class Plan(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    request_id: str = Field(min_length=1, max_length=100)
    expected_version: int = Field(ge=0)
    actions: list[Action] = Field(min_length=1, max_length=32)
    goals: dict[str, Any] = Field(default_factory=dict)

    @field_validator("goals", mode="before")
    @classmethod
    def _null_goals_are_empty(cls, value: Any) -> Any:
        return {} if value is None or value == "" else value
```

* `extra="forbid"` e `strict=True` rifiutano campi aggiunti dall'LLM e conversioni implicite di tipo.
* L'unica eccezione è `goals`: `null` e `""` diventano `{}`. L'LLM manda spesso un valore vuoto invece di omettere un campo facoltativo, e tutti e tre significano "nessun vincolo". Senza questa conversione ogni invio del genere veniva rifiutato e costava un passo del turno. Qualsiasi altra stringa resta rifiutata e lo schema mostrato all'LLM non cambia.
* Dopo lo schema, il `ModelBinding` del caso di studio esegue `validate_plan` (tipo di azione, parametri e valori ammessi).
* Un piano non conforme restituisce `status: invalid_request` e il gate lo trasforma in `REPLAN`: nulla raggiunge gli ASM e il Planner riceve il motivo, seguito da un'istruzione: correggere solo il formato senza togliere azioni o vincoli, oppure spiegare all'utente che la richiesta non è eseguibile (vedi [Architettura](Architettura), §3.2).

Gli esiti operativi del server hanno questi `status`:

| Status | Significato | Verdetto del gate |
| :--- | :--- | :--- |
| `completed` | Il gateway ha una decisione (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`). | la decisione diventa il verdetto (vedi `FINAL_DECISIONS`) |
| `invalid_request` | Piano rifiutato da schema o binding. | `REPLAN` |
| `recovery_required` | Incoerenza o errore di AsmetaS: il gateway rifiuta ogni scrittura fino al riavvio. | `ERROR`, fine turno |


---

## 7. Confronto Componenti

| Componente | Collocazione | Comunicazione | Contratto |
| :--- | :--- | :--- | :---: |
| **`PlannerNode`** | In-process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **`FormalGateNode`** | In-process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **Server MCP del caso di studio** | Out-of-process (subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Pydantic (`Plan`) + `readOnlyHint`** |
| **AsmetaS-web-service** | Servizio esterno | HTTP / REST (porta 8080) | API REST fissa |
