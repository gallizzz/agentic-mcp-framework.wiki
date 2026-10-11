# Federazione Agent-to-Agent (A2A) e Contratti

Questa pagina descrive come il framework implementa la comunicazione **Agent-to-Agent (A2A)** sfruttando **MCP (Model Context Protocol)** come livello di trasporto e l'**Agent Card** come contratto di governance.

---

## 1. Mappa dei Protocolli e Architettura

L'architettura separa chiaramente l'orchestrazione interna (in memoria) dalla comunicazione verso i moduli esterni:

```mermaid
flowchart TD
    subgraph Cloud["External API"]
        GeminiAPI["Google Gemini API"]
    end

    subgraph Host["LangGraph Host (In-Process Memory)"]
        Planner["PlannerNode (LLM)"]
        Gate["FormalGateNode (Formal Guard)"]
        EnvNode["EnvironmentNode (Executor)"]

        Planner -->|"1. Proposed Candidate Action"| Gate
        Gate -->|"2. Approved / Sanitised Action"| EnvNode
        EnvNode -->|"3. Execution Observation"| Planner
    end

    Planner <-->|"HTTPS / REST"| GeminiAPI

    subgraph MCPSubprocesses["Server MCP Esterni"]
        AsmetaS["AsmetaSEnforcerGuard<br/><code>agent-card.json</code>"]
        Actuator["VehicleActuatorEnvironment<br/><code>agent-card.json</code>"]
    end

    Gate <-->|"A2A via MCP (sanitise_action)"| AsmetaS
    EnvNode <-->|"A2A via MCP (execution tools)"| Actuator

    subgraph BackendRuntime["Java Backend"]
        AsmetaSServer["AsmetaS Web Service"]
    end

    AsmetaS <-->|"HTTP / REST"| AsmetaSServer

```

---

## 2. Come funziona "A2A over MCP"

MCP nasce come protocollo *Agent-to-Tool* (LLM $\rightarrow$ Strumento). Il framework lo estende a **Agent-to-Agent (A2A)** sovrapponendo tre livelli:

1. **Trasporto (JSON-RPC 2.0 su `stdio`)**: gestisce il passaggio di messaggi tra il processo principale e i server esterni in modo isolato.
2. **Messaggistica (MCP Protocol)**: espone le capacità degli agenti esterni come *skills* invocabili (`tools/call`, `tools/list`).
3. **Governance A2A (Agent Card & Pydantic)**: definisce la natura dell'agente (`type: deterministic`), valida le abilità prima dell'avvio e garantisce la struttura dei verdetti (`APPROVED`, `VIOLATION`, `ERROR`).

---

## 3. Flusso di Esecuzione in 3 Passi

1. **Handshake di Avvio**: l'Host legge `agent-card.json`, avvia i server MCP e verifica che i tool reali corrispondano alle *skills* dichiarate.
2. **Intercettazione e Sanitizzazione**:
   - L'LLM propone un'azione (*candidate action*).
   - Il `FormalGateNode` la blocca e la invia ad AsmetaS via MCP (`sanitise_action`).
   - AsmetaS esegue la regola ASM e restituisce il verdetto sanificato.
3. **Esecuzione o Re-planning**: se l'azione è approvata (o sanificata), viene inviata al server dell'ambiente; altrimenti viene richiesta una nuova pianificazione.

---

## 4. Struttura Sintetica dell'Agent Card (`agent-card.json`)

```json
{
  "name": "AsmetaSEnforcerGuard",
  "version": "1.0.0",
  "type": "deterministic",
  "protocol": "mcp",
  "transport": "stdio",
  "entrypoint": {
    "command": "python",
    "args": ["mcp_server/asmetas/asmetas_mcp_server.py"]
  },
  "skills": [
    { "name": "sanitise_action", "description": "Verifica l'azione rispetto al modello ASM" },
    { "name": "start_enforcer", "description": "Avvia la sessione AsmetaS" },
    { "name": "stop_enforcer", "description": "Termina la sessione AsmetaS" }
  ],
  "contract": {
    "supported_verdicts": ["APPROVED", "VIOLATION", "ERROR"],
    "default_safe_action": "STOP"
  }
}
```

---

## 5. Confronto Componenti

| Componente | Collocazione | Comunicazione | Agent Card? |
| :--- | :--- | :--- | :---: |
| **`PlannerNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | ❌ No |
| **`FormalGateNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | ❌ No |
| **`AsmetaSEnforcerGuard`** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Sì** |
| **`VehicleActuatorEnvironment`** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Sì** |