# Federazione Agent-to-Agent (A2A) e Contratti

Questa pagina illustra il modello di cooperazione **Agent-to-Agent (A2A)** realizzato sopra il **Model Context Protocol (MCP)**, mostrando come il framework definisce e convalida a runtime i contratti tra i vari componenti.

---

## 1. Il Modello Proposer–Verifier (Actor–Supervisor)

Invece di usare uno script monolitico, il sistema separa nettamente le responsabilità tra chi pianifica, chi verifica e chi esegue:

```mermaid
flowchart LR
    subgraph Proposer["Agente 1: Proponente (Probabilistico)"]
        Planner["PlannerNode (LLM Gemini)<br/>Processo LangGraph"]
    end

    subgraph Contratto["Contratto A2A (agent-card.json)"]
        Card["Regole d'Ingaggio:<br/>• Identità e protocollo<br/>• Skills e firme<br/>• Schemi Pydantic"]
    end

    subgraph Verifier["Agente 2: Verificatore (Deterministico)"]
        Guard["AsmetaSEnforcerGuard<br/>Server MCP AsmetaS (stdio)"]
    end

    subgraph Environment["Attuatore / Target System"]
        Actuator["VehicleActuatorEnvironment<br/>Server MCP Veicolo (stdio)"]
    end

    Proposer <-->|"MCP stdio (A2A)"| Verifier
    Proposer <-->|"MCP stdio (A2A)"| Environment
    Contratto -.->|"Validazione runtime"| Verifier
    Contratto -.->|"Validazione runtime"| Environment
```

1. **Proponente (`PlannerNode`)**: modulo basato su LLM che genera le intenzioni d'azione (candidate actions).
2. **Verificatore / Supervisore (`AsmetaSEnforcerGuard`)**: componente deterministico che valuta le azioni proposte rispetto alle regole della specifica formale ASM.
3. **Ambiente (`VehicleActuatorEnvironment`)**: il sistema target (simulatore o hardware reale) che applica i comandi validati.

---

## 2. Ruolo del Model Context Protocol (MCP)

Il **Model Context Protocol (MCP)**, standard onpensource promosso dall'ecosistema dell'AI agentica, permette di:
* **Eseguire i componenti in processi separati**: il guardiano formale e l'attuatore fisico girano come sottoprocessi isolati con comunicazione bidirezionale su standard input/output (`stdio`).
* **Isolamento dei guasti**: un crash o un memory leak in uno dei server esterni non compromette l'agente principale.
* **Neutralità linguistica**: i server MCP possono essere scritti in Python, Java, Rust o Node.js; l'agente comunica sempre tramite messaggi JSON-RPC standardizzati.

---

## 3. Contratto e Validazione via Agent Card (agent-card.json)

Se MCP copre il livello di trasporto (tools/list, tools/call), l'Agent Card definisce il contratto operativo (A2A). La classe [agent/agent_card.py] gestisce tre aspetti chiave:

### 3.1 Discovery Dinamica (Nessuna Configurazione Hardcoded)
All'avvio, `agent_graph.py` non ha percorsi hardcoded verso i file Python dei server. Legge il file `agent-card.json` della cartella del server, da cui estrae:
- Nome e versione del servizio (`name`, `version`, `type`).
- Modalità di avvio (`entrypoint.command`, `entrypoint.args`).
- Trasporto e variabili d'ambiente.

Il metodo `to_mcp_server_config()` converte direttamente l'Agent Card nel dizionario di configurazione atteso da `MultiServerMCPClient`.

### 3.2 Skill Handshake (Verifica delle Competenze)
Prima di avviare il grafo, il client MCP interroga i server esterni per ottenere i tool effettivamente registrati. Il metodo `validate_mcp_tools(tools)` confronta i tool registrati con l'elenco delle `skills` pattuite nell'Agent Card:
- Se manca una skill dichiarata, viene sollevato un alert o bloccata la sessione.
- Se l'elenco coincide, la sessione viene confermata:
  ```text
  [A2A Verified] All 7 skills from 'AsmetaSEnforcerGuard' contract confirmed.
  [A2A Verified] All 2 skills from 'VehicleActuatorEnvironment' contract confirmed.
  ```

### 3.3 Validazione dello Schema a Runtime
Quando il Formal Gate riceve l'esito da AsmetaS (sanitise_action), la risposta viene validata tramite il modello Pydantic SanitiseContractResult:
- Verifica che lo status sia valido (success, error).
- Controlla che il verdetto appartenga ai valori previsti (APPROVED, VIOLATION, ERROR).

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

L'Agent Card si applica solo ai componenti che girano come processi distinti. I nodi interni del grafo LangGraph non ne hanno bisogno:

| Componente | Natura | Collocazione | Ha una Agent Card? | Rationale |
| :--- | :--- | :--- | :---: | :--- |
| **`PlannerNode`** | Nodo Logico | In-Process (Python) | ❌ No | Classe Python interna, condivide `AgentState` in RAM. |
| **`FormalGateNode`** | Nodo Logico | In-Process (Python) | ❌ No | Middleware interno del grafo LangGraph. |
| **`EnvironmentNode`**| Nodo Logico | In-Process (Python) | ❌ No | Dispatcher interno verso i tool MCP. |
| **`VehicleActuatorEnvironment`** | Server MCP | Out-of-Process (stdio) | **✅ Sì** | Processo esterno; dichiara probe e attuatori contrattuali. |
| **`AsmetaSEnforcerGuard`** | Server MCP | Out-of-Process (stdio) | **✅ Sì** | Supervisore deterministico esterno; dichiara il ciclo di vita formale. |

---
