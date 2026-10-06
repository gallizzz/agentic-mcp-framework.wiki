# Federazione Agent-to-Agent (A2A) e Contratti

Questa pagina approfondisce il modello di cooperazione **Agent-to-Agent (A2A)** implementato sopra il protocollo standard **Model Context Protocol (MCP)**, spiegando come il framework stabilisca e convalidi contratti formali tra componenti a runtime.

---

## 1. Il Modello Proposer–Verifier (Actor–Supervisor)

Nell'architettura del framework, i componenti software non sono semplici script monolitici, ma entità eterogenee che collaborano con ruoli complementari:

```mermaid
flowchart LR
    subgraph Proposer["🤖 Agente 1: Proponente (Probabilistico)"]
        Planner["PlannerNode (LLM Gemini)<br/>Ospitato nel processo LangGraph"]
    end

    subgraph Contratto["📇 Contratto A2A (agent-card.json)"]
        Card["Regole di Ingaggio Formale:<br/>• Identità e protocollo<br/>• Skills e firme contrattuali<br/>• Schemi di ritorno Pydantic"]
    end

    subgraph Verifier["🛡️ Agente 2: Verificatore (Deterministico)"]
        Guard["AsmetaSEnforcerGuard<br/>Server MCP AsmetaS (Processo stdio)"]
    end

    subgraph Environment["🌐 Attuatore / Target System"]
        Actuator["VehicleActuatorEnvironment<br/>Server MCP Veicolo (Processo stdio)"]
    end

    Proposer <-->|"MCP stdio (A2A)"| Verifier
    Proposer <-->|"MCP stdio (A2A)"| Environment
    Contratto -.->|"Validazione a runtime"| Verifier
    Contratto -.->|"Validazione a runtime"| Environment
```

1. **Il Proponente (`PlannerNode`)**:
   - Agente probabilistico basato su LLM.
   - Esprime intenzioni ad alto livello sotto forma di invocazioni di strumenti candidate.
2. **Il Verificatore / Supervisore (`AsmetaSEnforcerGuard`)**:
   - Agente deterministico e simbolico.
   - Non propone azioni creative, ma supervisiona le candidate action rispetto a una specifica formale rigorosa (ASM).
3. **L'Ambiente (`VehicleActuatorEnvironment`)**:
   - Il target system concreto (veicolo, drone, robot o simulatore) che detiene lo stato fisico e applica le attuazioni.

---

## 2. Perché MCP come Protocollo di Trasporto?

Il **Model Context Protocol (MCP)**, standard aperto promosso dall'ecosistema dell'AI agentica, permette di:
* **Eseguire i componenti in processi separati**: il guardiano formale e l'attuatore fisico girano come sottoprocessi isolati con comunicazione bidirezionale su standard input/output (`stdio`).
* **Isolamento dei guasti**: un crash o un memory leak in uno dei server esterni non compromette l'agente principale.
* **Neutralità linguistica**: i server MCP possono essere scritti in Python, Java, Rust o Node.js; l'agente comunica sempre tramite messaggi JSON-RPC standardizzati.

---

## 3. Il Ruolo dell'Agent Card (`agent-card.json`)

Mentre il protocollo MCP di base standardizza il trasporto (`tools/list`, `tools/call`), **l'Agent Card** eleva la connessione al livello di **contratto Agent-to-Agent (A2A)**.

Nel modulo [`agent/agent_card.py`], la classe `AgentCard` implementa tre pilastri fondamentali:

### 3.1 Dynamic Discovery (Nessuna Configurazione Hardcoded)
All'avvio, `agent_graph.py` non ha percorsi hardcoded verso i file Python dei server. Legge il file `agent-card.json` della cartella del server, da cui estrae:
- Nome e versione del servizio (`name`, `version`, `type`).
- Modalità di avvio (`entrypoint.command`, `entrypoint.args`).
- Trasporto e variabili d'ambiente.

Il metodo `to_mcp_server_config()` converte direttamente l'Agent Card nel dizionario di configurazione atteso da `MultiServerMCPClient`.

### 3.2 Skill Handshake (Verifica delle Competenze)
Prima di avviare il grafo, il client MCP interroga i server esterni per ottenere i tool effettivamente registrati. Il metodo `validate_mcp_tools(tools)` confronta i tool registrati con l'elenco delle `skills` pattuite nell'Agent Card:
- Se mancano delle abilità essenziali, viene sollevato un alert o bloccata la sessione.
- Se tutte le skill sono presenti, viene confermata la conformità:
  ```text
  🛡️ [A2A Verified] All 7 skills from 'AsmetaSEnforcerGuard' contract confirmed.
  🌐 [A2A Verified] All 2 skills from 'VehicleActuatorEnvironment' contract confirmed.
  ```

### 3.3 Runtime Schema Enforcement (Validazione Pydantic)
Ogni volta che il Formal Gate riceve un verdetto da AsmetaS (`sanitise_action`), il risultato non viene accettato passivamente come testo libero:
- Viene validato contro il modello Pydantic `SanitiseContractResult`.
- Verifica che il campo `status` sia consentito (`success`, `error`), che il verdetto appartenga al set di invarianti attesi (`APPROVED`, `VIOLATION`, `ERROR`) e che l'eventuale azione sanificata contenga parametri validi.

---

## 4. Struttura di un'Agent Card

Esempio del contratto del guardiano formale ([`mcp_server/asmetas/agent-card.json`]:

```json
{
  "name": "AsmetaSEnforcerGuard",
  "version": "1.0.0",
  "description": "Deterministic safety runtime enforcer backed by AsmetaS ASM models.",
  "type": "deterministic",
  "protocol": "mcp",
  "transport": "stdio",
  "entrypoint": {
    "command": "python",
    "args": ["mcp_server/asmetas/asmetas_mcp_server.py"]
  },
  "skills": [
    {
      "name": "sanitise_action",
      "description": "Evaluates candidate action against formal ASM invariants."
    },
    {
      "name": "start_enforcer",
      "description": "Starts an AsmetaS runtime session for an ASM model."
    },
    {
      "name": "stop_enforcer",
      "description": "Terminates an active formal session."
    },
    {
      "name": "list_models",
      "description": "Queries loaded ASM models and libraries."
    },
    {
      "name": "upload_model",
      "description": "Uploads an ASM model file to the AsmetaS service."
    },
    {
      "name": "upload_library",
      "description": "Uploads an ASM auxiliary library."
    },
    {
      "name": "delete_model",
      "description": "Removes a model from the server."
    }
  ],
  "contract": {
    "supported_verdicts": ["APPROVED", "VIOLATION", "ERROR"],
    "default_safe_action": "STOP"
  }
}
```

---

## 5. Perché i Nodi Interni NON hanno una Card?

Nel framework vige una chiara distinzione tra entità *In-Process* e server *Out-of-Process*:

| Componente | Natura | Collocazione | Ha una Agent Card? | Rationale |
| :--- | :--- | :--- | :---: | :--- |
| **`PlannerNode`** | Nodo Logico | In-Process (Python) | ❌ No | Classe Python interna, condivide `AgentState` in RAM. |
| **`FormalGateNode`** | Nodo Logico | In-Process (Python) | ❌ No | Middleware interno del grafo LangGraph. |
| **`EnvironmentNode`**| Nodo Logico | In-Process (Python) | ❌ No | Dispatcher interno verso i tool MCP. |
| **`VehicleActuatorEnvironment`** | Server MCP | Out-of-Process (stdio) | **✅ Sì** | Processo esterno; dichiara probe e attuatori contrattuali. |
| **`AsmetaSEnforcerGuard`** | Server MCP | Out-of-Process (stdio) | **✅ Sì** | Supervisore deterministico esterno; dichiara il ciclo di vita formale. |

---

## 6. Pagine Correlate
* [Architettura & Framework](Architettura-&-Framework)
* [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)
* [Integrazioni](Integrazioni)
