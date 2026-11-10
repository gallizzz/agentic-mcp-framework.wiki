# Architettura

Questa pagina descrive l'architettura logica e software di **agentic-mcp-framework**: come l'orchestrazione a stati di **LangGraph** si integra con il **Model Context Protocol (MCP)** e con la verifica formale deterministica a runtime basata su **AsmetaS**.

---

## 1. Visione d'Insieme: Il Pattern Neuro-Simbolico

I modelli linguistici di grandi dimensioni (LLM) sono potenti per il ragionamento ad alto livello, la comprensione delle intenzioni umane e la decomposizione di compiti, ma sono intrinsecamente **probabilistici**: possono allucinare, violare vincoli e non offrono garanzie matematiche di correttezza.

Nelle applicazioni mission-critical (robotica medica, sistemi industriali, dispositivi sanitari) l'attuazione diretta da parte di un LLM è inaccettabile.

**agentic-mcp-framework** risolve questa sfida con un'architettura **neuro-simbolica**:
* **Componente Neurale (Probabilistica)**: l'LLM opera come *Planner*, comprende l'utente e pianifica le azioni.
* **Componente Simbolica (Deterministica)**: il *Formal Gate* inoltra ogni azione al server MCP del caso di studio. Il server la verifica con i modelli **ASM** (*Abstract State Machines*) eseguiti su **AsmetaS**, la esegue sul sistema live e restituisce la decisione.

Il sistema separa il motore generico (`core/`), il framework di enforcement (`enforcement/`), i casi di studio (`use_cases/`), i modelli ASM (`resources/`) e il servizio esterno di verifica formale.

```mermaid
flowchart TD
    User["Utente (CLI stdin / stdout)"]

    subgraph AgentFramework["agentic-mcp-framework"]
        direction TB

        subgraph Core["core/ (motore generico, nessuna logica di dominio)"]
            Main["agent_graph.py (Entrypoint / Orchestratore)"]
            Config["config.py (UseCaseConfig, load_use_case)"]
            Planner["Planner Node (LLM: Gemini)"]
            FormalGate["Formal Gate Node (Deterministico, fail-closed)"]
        end

        subgraph Server["Processo del server MCP del caso di studio"]
            UseCase["use_cases/nome/ (mcp_server.py, binding.py, enforcement.json)"]
            Enforcement["enforcement/ (bootstrap, facciata MCP, gateway, preview, runtime)"]
        end

        Resources["resources/ (modelli ASM e librerie)"]

        Main --> Config
        Main --> Planner
        Planner -->|Proposta azione| FormalGate
        FormalGate -->|Decisione o feedback| Planner
        FormalGate -.->|submit_plan e letture via MCP stdio| Enforcement
        UseCase --> Enforcement
        Resources -.->|caricati all'avvio| Enforcement
    end

    AsmetaSWS["AsmetaS-web-service (Java / Spring Boot)\nServizio REST esterno (FOSelab), NON MODIFICABILE\nConserva ed esegue i file .asm"]

    User <-->|Richieste / Risposte| Main
    Enforcement <-->|HTTP / REST porta 8080| AsmetaSWS
```

Il grafo LangGraph ha solo due nodi, **Planner** e **Formal Gate**. Non c'è un nodo che esegue le azioni dopo il gate: l'esecuzione sul sistema live avviene dentro il server MCP, solo dopo la verifica. Il Formal Gate esegue direttamente soltanto i tool dichiarati di sola lettura.

> [!NOTE]
> Il meccanismo di verifica (scheduler, preview su gemello, commit con ACK) è descritto in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

---

## 2. Struttura del Progetto: Core, Enforcement e Casi di Studio

```text
core/                         Motore di orchestrazione generico (indipendente dal dominio)
  agent_graph.py              Entrypoint: grafo LangGraph Planner <-> Formal Gate, sessione MCP, ciclo CLI
  agent_state.py              Schema dello stato condiviso (AgentState)
  planner_node.py             Nodo LLM e routing del planner
  formal_gate_node.py         Formal Gate: letture dirette, submit_plan, blocco di tutto il resto
  cli_formatter.py            Rendering terminale (Rich) e lettura dell'input
  config.py                   UseCaseConfig e caricamento del caso di studio
  mcp_utils.py                Decodifica delle risposte dei tool MCP
enforcement/                  Framework di enforcement (esterno a LangGraph, senza dominio)
  contracts.py                Tipi condivisi, protocollo ModelBinding, contratto con il Formal Gate
  rest_client.py              Client REST multi-sessione verso AsmetaS-web-service
  asm_runtime.py              Ciclo di vita delle sessioni, ricostruzione del gemello
  preview_orchestrator.py     Simulazione di correzione e azioni residue sul gemello
  gateway.py                  Richiesta -> enforcer -> preview -> commit sul live -> ACK
  deploy.py                   Caricamento dei modelli su AsmetaS
  mcp_facade.py               Tool MCP get_system_state, get_plan_status, submit_plan
  bootstrap.py                Entry point run_mcp_server e run_scenario_cli
use_cases/
  pillbox/                    Portapillole simulato (caso di studio di riferimento)
    config.py                 USE_CASE = UseCaseConfig(...)
    mcp_server.py             Chiama enforcement.bootstrap.run_mcp_server
    binding.py                Implementazione di ModelBinding
    enforcement.json          Modelli da caricare e parametri fidati
    run_scenario.py           Esecuzione di scenari JSON senza LLM
    scenarios/                M1, M2-A, M2-B, M2-C
resources/
  models/                     Modelli ASM (scheduler, PreviewCoordinator, pillboxDevice, ...)
  libraries/                  Librerie ASM (StandardLibrary.asm)
```

### 2.1 `core/`: motore di orchestrazione generico
* **Ruolo:** orchestrare Planner e Formal Gate con LangGraph. La conversazione resta in memoria per tutta la chat (`InMemorySaver`); a ogni turno si azzerano contatori e verdetto.
* **Cosa NON include:**
  - i modelli formali ASM (`.asm`), che stanno in `resources/`;
  - logica di dominio: il Planner scopre i tool via introspection MCP, il Formal Gate riconosce i tool di sola lettura dall'annotazione `readOnlyHint` e ogni parametro di dominio arriva da `UseCaseConfig`;
  - il motore di verifica: le decisioni arrivano dal server MCP del caso di studio.
* **Dipendenza da `enforcement/`:** il core importa solo `enforcement/contracts.py`, per il contratto con il server (nomi dei tool, decisioni finali, URL predefinito di AsmetaS). Il resto dell'enforcement gira nel processo del server.

### 2.2 `use_cases/<nome>/`: casi di studio
Ogni caso collega il motore a un dominio concreto. Contiene obbligatoriamente:
* `config.py` con `USE_CASE = UseCaseConfig(...)`;
* `binding.py` con l'implementazione del `ModelBinding`;
* la configurazione di enforcement (`enforcement.json`), con i modelli da caricare da `resources/` e i parametri fidati;
* `mcp_server.py`, che chiama `enforcement.bootstrap.run_mcp_server`.

Facoltativo: `run_scenario.py`, per esperimenti controllati senza LLM.

Il caso attivo si sceglie con la variabile `USE_CASE` del `.env`. La variabile è obbligatoria e senza default: se manca, se il caso non esiste o se la configurazione è incompleta, l'avvio si blocca elencando i casi disponibili.

### 2.3 `UseCaseConfig` [`core/config.py`]
Tutto ciò che il motore deve sapere su un dominio è racchiuso in una dataclass immutabile:

| Campo | Descrizione | Valore per `pillbox` |
| :--- | :--- | :--- |
| `mcp_server_command` | Comando stdio del server MCP del caso di studio. | `python use_cases/pillbox/mcp_server.py` |
| `max_steps_per_turn` | Limite di passi del Planner per turno (almeno 1). | `6` (default `3`) |
| `planner_hints` | Istruzioni di dominio aggiunte al prompt del Planner. | cosa rappresenta il sistema, formato degli orari verso l'utente (il resto arriva dal binding) |

La logica di verifica non compare qui: modelli, finestre cliniche e gap minimi stanno in `enforcement.json` e negli ASM.

### 2.4 `enforcement/`: framework di enforcement
Orchestra più modelli ASM su AsmetaS-web-service, senza AsmetaComp. Gira nel processo del server MCP del caso di studio, **esterno a LangGraph**. Le decisioni di safety restano negli ASM; Python avvia le sessioni, esegue i passi, collega output e input e verifica la correlazione tra richiesta, preview, comando e ACK. Il confine con il dominio è il protocollo `ModelBinding`, implementato in `use_cases/<nome>/binding.py`: traduce richieste, comandi e osservazioni da e verso gli I/O degli ASM. Il dettaglio dei moduli è in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

### 2.5 `AsmetaS-web-service`: servizio esterno
Applicazione Java (JRE 17+, Spring Boot) di [foselab/AsmetaS-web-service](https://github.com/foselab/AsmetaS-web-service), in ascolto sulla porta `8080`. **Non è modificabile**: va considerata un servizio REST black-box. Conserva ed esegue i modelli e le librerie ASM, che l'enforcement carica all'avvio (vedi [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)).

---

## 3. Anatomia dei Nodi LangGraph

Lo `StateGraph` è tipizzato da `AgentState` [`core/agent_state.py`]:
* `messages`: la conversazione;
* `guard_verdict`: la decisione dell'enforcer così com'è (`ALLOW`, `REPLACE`, `REPLAN`, `BLOCK`) oppure un esito proprio del gate (`BYPASS`, `ERROR`);
* `guard_feedback`: il motivo del verdetto;
* `planner_steps`: contatore dei passi del turno;
* `final_answer_only`: impostato dal gate, il Planner può solo rispondere.

```mermaid
flowchart LR
    Start([Messaggio utente]) --> Planner
    Planner -->|tool proposto| Gate[Formal Gate]
    Planner -->|risposta| End([Fine turno])
    Gate -->|BYPASS: lettura eseguita| Planner
    Gate -->|ALLOW / REPLACE / REPLAN| Planner
    Gate -->|BLOCK: solo risposta| Planner
    Gate -->|ERROR| End
```

### 3.1 `PlannerNode` [`core/planner_node.py`]
* **Responsabilità**: interagisce con l'operatore, mantiene il contesto e formula l'azione candidata con tool-calling nativo.
* **Prompt di sistema**: il testo generico, senza riferimenti a un dominio, è in `core/planner_prompt.md`; `PlannerNode` lo legge all'avvio e vi accoda le istruzioni di `planner_hints` (se il file manca l'avvio si blocca). È breve (sei regole) perché ciò che il codice garantisce o che il gate scrive nel risultato non viene ripetuto. Contiene la semantica dei marker del Formal Gate (unica fonte da cui l'LLM deduce l'esito della verifica), la regola di inviare tutte le azioni richieste in un solo `submit_plan` con al massimo una tool call per risposta, la regola di spiegare i motivi solo con `reason_explanation` (con parole proprie, senza citarla, senza mostrare all'utente nomi dei verdetti o codici di motivo e senza aggiungere cause) e il divieto di sostituire una richiesta non supportata con un'azione dall'effetto diverso. I tool non sono elencati nel prompt: l'LLM ne riceve nomi, descrizioni e schemi tramite function calling (`bind_tools`). Le azioni ammesse e il significato dei motivi arrivano quindi dalla descrizione di `submit_plan` e dal risultato del server, forniti dal binding. Il prompt e le descrizioni sono in inglese.
* **Limite di passi**: raggiunto `max_steps_per_turn`, l'LLM può solo produrre la risposta finale (`tool_choice="none"`). Se restituisce comunque una tool call o una risposta vuota, la chiamata non viene eseguita e l'utente riceve un avviso fisso.
* **Routing**: `planner_router` invia al `formal_gate` se l'ultimo messaggio contiene una `tool_call`, il limite non è superato e `final_answer_only` è falso; altrimenti termina il turno.

### 3.2 `FormalGateNode` [`core/formal_gate_node.py`]
* **Responsabilità**: è l'unico punto di passaggio delle azioni dell'agente. Non decide la sicurezza, che spetta agli ASM, ma applica le regole fail-closed e usa la decisione del server come verdetto, aggiungendo le istruzioni per il Planner.
* **Fail-closed**: ogni tool call passa dal gate, e solo due categorie di tool hanno una via aperta:
  - i tool con annotazione MCP `readOnlyHint` vengono eseguiti direttamente (verdetto `BYPASS`);
  - `submit_plan` va al server MCP, che verifica ed esegue.

  Qualsiasi altro tool termina il turno con `ERROR`.
* **`request_id` assegnato dal gate**: un identificativo nuovo a ogni invio, l'LLM non lo sceglie mai.
* **Una sola azione per risposta**: se l'LLM propone più tool call nello stesso messaggio, viene valutata solo la prima; le altre ricevono un `ToolMessage` di errore.
* **Decisioni finali** (`FINAL_DECISIONS` in `enforcement/contracts.py`): il gate usa la decisione del server come verdetto, senza tradurla. Il messaggio per il Planner inizia con `[FORMAL GATE: <decisione>]`.

| Decisione (= verdetto) | Cosa succede |
| :--- | :--- |
| `ALLOW` | Azione eseguita come proposta; il Planner prosegue. |
| `REPLACE` | Eseguita la versione corretta dall'enforcer (shielding, marker `[FORMAL GATE: REPLACE - SHIELDING APPLIED]`); il Planner prosegue. |
| `REPLAN` | Nulla eseguito; il Planner riceve il motivo e ripianifica. |
| `BLOCK` | Nulla eseguito; il Planner può solo spiegare all'utente (`final_answer_only`). Il risultato si chiude con `BLOCK_INSTRUCTION`: spiegare il motivo e cosa l'utente potrebbe cambiare nella richiesta. |

* **Altri esiti**:
  - piano rifiutato prima degli ASM (`invalid_request`, per schema o binding) → `REPLAN`. Dopo il motivo il gate aggiunge `REJECTED_PLAN_INSTRUCTION`: se è sbagliato solo il formato, il Planner lo corregge e reinvia lo stesso piano senza togliere azioni o vincoli dell'utente; se la richiesta non è eseguibile, non la modifica e lo spiega all'utente;
  - `recovery_required`, decisione fuori da `FINAL_DECISIONS` o errore di trasporto → `ERROR`, fine turno, nessuna azione di ripiego. Il messaggio indica se il comando è stato applicato, non applicato o sconosciuto.
* **Testi per il Planner**: i testi fissi (marker e istruzioni) sono costanti in cima al file; quelli con valori da inserire (REPLACE e azioni rimanenti) li costruiscono `_shielding_notice` e `_remaining_actions_notice`. Le istruzioni stanno nel risultato e non nel prompt perché sono l'ultima cosa che l'LLM legge prima di agire o rispondere: dopo un `BLOCK` la risposta finale è generata con i tool disattivati e le regole del solo prompt venivano seguite in modo discontinuo.
* **Azioni rimanenti**: dopo `ALLOW` o `REPLACE` il gate elenca al Planner le azioni del piano ancora da eseguire. Viene eseguita al massimo la prima azione di ogni invio; le altre vanno reinviate una alla volta nello stesso turno.

### 3.3 Routing dopo il Gate [`core/agent_graph.py`]
`gate_router` rimanda sempre al `planner` per `BYPASS`, `ALLOW`, `REPLACE`, `REPLAN` e `BLOCK`; dopo `BLOCK` il Planner può solo rispondere. `ERROR` termina il turno su `END`.

---

## 4. Avvio e Fail-Fast

Se AsmetaS non è raggiungibile o un modello non si carica, il server MCP termina e la chat non parte (fail-fast). La sequenza di avvio e i controlli dell'handshake sono in [Integrazione MCP](Integrazione-MCP#4-avvio-e-fail-fast).

---

## 5. Flusso Operativo Runtime

Durante la chat, ogni messaggio utente segue questa pipeline:

```mermaid
sequenceDiagram
    autonumber
    actor Utente
    participant Planner as Planner (Gemini LLM)
    participant Gate as Formal Gate Node
    participant Server as Server MCP del caso di studio (enforcement)

    Utente->>Planner: Intenzione o comando utente
    Planner->>Gate: Tool call proposta
    alt Tool annotato readOnlyHint
        Gate->>Server: BYPASS: lettura
        Server-->>Gate: risultato
        Gate-->>Planner: risultato della lettura
    else Tool attuativo diverso da submit_plan
        Gate-->>Utente: ERROR: azione bloccata, fine turno
    else submit_plan
        Gate->>Server: submit_plan (request_id assegnato dal gate)
        Server->>Server: enforcer ASM, preview, commit sul live, ACK
        alt ALLOW / REPLACE
            Server-->>Gate: azione eseguita (originale o corretta)
            Gate-->>Planner: ALLOW / REPLACE con esito e azioni rimanenti
        else REPLAN o piano rifiutato prima degli ASM
            Server-->>Gate: nessuna modifica, motivo
            Gate-->>Planner: feedback per ripianificare
        else BLOCK
            Server-->>Gate: nessuna modifica, motivo
            Gate-->>Planner: BLOCK, solo risposta finale
        else errore operativo
            Gate-->>Utente: ERROR con l'esito del comando, fine turno
        end
    end
    Planner->>Utente: Risposta finale
```


Corrispondenza con le fasi del layer agentico del documento guida:

| Fase | Dove avviene | Dettaglio |
| :--- | :--- | :--- |
| `load_context` | Planner + `get_system_state` | lettura dello stato, bypass del gate (`readOnlyHint`) |
| `plan` | Planner (Gemini) | costruisce `submit_plan` con `expected_version`, azioni e goal |
| `submit` | Formal Gate | assegna un `request_id` nuovo e chiama `submit_plan` sulla sessione persistente |
| `route` | router del gate | usa la decisione come verdetto se è in `FINAL_DECISIONS`, altrimenti `ERROR` |
| `advance` / `replan` | Planner | dopo `ALLOW`/`REPLACE` rilegge lo stato e invia l'azione successiva; dopo `REPLAN` ripianifica con il motivo; al massimo `max_steps_per_turn` (6) passi per turno |
| `respond` | Planner | risposta finale; dopo `BLOCK` è l'unica cosa ammessa (`final_answer_only`) |

---

## 6. Disaccoppiamento della UI: `cli_formatter.py`

La formattazione terminale è isolata in [`core/cli_formatter.py`]:
* **Incapsulamento di Rich**: stile, colori, pannelli, tabelle, markdown e spinner risiedono in questo modulo.
* **Rendering dello step**: `print_step_update(step_data)` mostra in tempo reale le proposte del Planner e i verdetti del gate (`ALLOW` in verde, `REPLACE` e `REPLAN` in giallo, `BLOCK` ed `ERROR` in rosso, `BYPASS` in grigio).
* **Input**: un testo incollato resta un unico messaggio fino a Invio.
* **Astrazione del testo**: `extract_text_content()` estrae il testo escludendo firme o metadati interni dei provider LLM.

---

## 7. Linee Guida per Modifiche Future

1. **Modelli ASM solo in `resources/`**: non copiare file `.asm` in altre cartelle.
2. **Non modificare il web service esterno**: ogni adattamento avviene nel client REST di `enforcement/`.
3. **Mantenere il Fail-Fast**: senza AsmetaS raggiungibile o senza i modelli richiesti, la sessione interattiva non deve partire.
4. **Mantenere il Fail-Closed**: solo i tool `readOnlyHint` possono saltare il gate e l'unico tool attuativo è `submit_plan`. Nessuna azione non verificata deve raggiungere il sistema.
5. **Indipendenza dal dominio**: `core/` ed `enforcement/` non assumono dettagli di alcun caso di studio. Per un nuovo dominio vedi [Nuovo Caso di Studio](Nuovo-Caso-di-Studio).
