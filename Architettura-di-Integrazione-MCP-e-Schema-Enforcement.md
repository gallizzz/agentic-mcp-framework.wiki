# Architettura di Integrazione MCP e Schema Enforcement

Questa pagina descrive come il framework implementa la comunicazione tra l'orchestrazione stocastica (*LangGraph*) e i servizi deterministici esterni, sfruttando **MCP (Model Context Protocol)** come livello di trasporto su `stdio` e modelli **Pydantic** per lo *schema enforcement* a runtime.

---

## 1. Mappa dei Protocolli e Architettura

L'architettura separa nettamente l'orchestrazione interna (*in-process*) dalla comunicazione verso i moduli esterni ed esecutivi (*out-of-process*):

```mermaid
flowchart TD
    subgraph Cloud["External API Layer"]
        GeminiAPI["Google Gemini API"]
    end

    subgraph Host["LangGraph Host (core/, In-Process Memory)"]
        Planner["PlannerNode (LLM)"]
        Gate["FormalGateNode (Formal Guard)"]
        EnvNode["EnvironmentNode (Executor)"]

        Planner -->|"1. Proposed Candidate Action"| Gate
        Gate -->|"2. Approved / Sanitised Action"| EnvNode
        EnvNode -->|"3. Execution Observation"| Planner
    end

    Planner <-->|"HTTPS / REST"| GeminiAPI

    subgraph MCPSubprocesses["Server MCP Esterni (stdio Subprocesses)"]
        AsmetaS["asmetas-formal-guard<br/><code>core/mcp_server/asmetas_mcp_server.py</code>"]
        Actuator["Server MCP dell'ambiente<br/><code>use_cases/&lt;nome&gt;/…</code>"]
    end

    Gate <-->|"MCP via stdio (sanitise_action)"| AsmetaS
    EnvNode <-->|"MCP via stdio (tool dell'ambiente)"| Actuator

    subgraph BackendRuntime["Java Backend"]
        AsmetaSServer["AsmetaS Web Service"]
    end

    AsmetaS <-->|"HTTP / REST"| AsmetaSServer
```

Entrambi i server sono configurati in `core/agent_graph.py` (`_build_mcp_config`) e collegati tramite `MultiServerMCPClient` di `langchain-mcp-adapters`:
* `asmetas_server`: comando fisso del core; riceve via variabili d'ambiente `ASMETAS_URL` e `ASMETA_MODEL_NAME` (preso da `UseCaseConfig.asm_model_name`).
* `environment_server`: comando definito da `UseCaseConfig.environment_mcp_command` del caso di studio attivo.

---

## 2. Come Funziona l'Integrazione MCP

MCP agisce come protocollo standardizzato di comunicazione **Agent-to-Tool** (Orchestratore $\rightarrow$ Servizio di Validazione / Strumento). L'infrastruttura si articola su tre livelli:

1. **Trasporto (JSON-RPC 2.0 su `stdio`)**: gestisce il passaggio di messaggi tra il processo principale e i server MCP esterni come sottoprocessi isolati, garantendo l'isolamento dei guasti (*fault isolation*).
2. **Messaggistica (Protocollo MCP)**: espone e invoca le capacità di validazione formale e gli strumenti dell'ambiente mediante le primitive standard `tools/list` e `tools/call`. Le **annotazioni MCP** dei tool (`readOnlyHint`) indicano al Formal Gate quali tool sono di sola lettura.
3. **Schema Enforcement (Pydantic)**: la risposta del motore formale viene convalidata a runtime con un modello Pydantic (`SanitiseResult`), vincolando la tassonomia dei verdetti (`APPROVED`, `VIOLATION`, `ERROR`) ed evitando eccezioni non gestite nel grafo. Lato ambiente, i parametri dei tool sono descritti da schemi `Literal` / `Field` che MCP espone all'LLM come JSON Schema.

---

## 3. Flusso di Esecuzione

Questo flusso descrive la modalità `sanitise`. La modalità `submit` è descritta in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

1. **Inizializzazione e Discovery MCP** (`setup_mcp_and_enforcer_session`):
   - l'host avvia i due server MCP come processi figli e ne scopre i tool;
   - verifica la presenza dei tool essenziali `sanitise_action`, `start_enforcer` e `list_models`;
   - carica i file di `asm_sources` sul web service AsmetaS e, tramite `list_models`, controlla che il modello ASM sia presente (se manca, l'avvio fallisce);
   - avvia la sessione formale con `start_enforcer`; all'uscita la chiude con `stop_enforcer`.
2. **Intercettazione e Sanitizzazione a Runtime**:
   - L'LLM nel `PlannerNode` propone un'azione candidata (*tool call*).
   - Se il tool è read-only, il `FormalGateNode` emette `BYPASS`; altrimenti sospende l'esecuzione e invia le variabili monitorate ad AsmetaS via MCP (`sanitise_action`).
   - Il simulatore ASM esegue uno step e il server MCP confronta `outAction` con `inputAction`, restituendo il verdetto validato dallo schema Pydantic.
3. **Esecuzione o Re-planning / Shielding**:
   - Se il verdetto è `APPROVED`, l'azione viene inoltrata all'`EnvironmentNode` per l'attuazione.
   - Se il verdetto è `VIOLATION` in politica di *Re-plan*, la richiesta viene bloccata e il report di errore formale viene reiniettato nel contesto dell'LLM.
   - Se la politica è *Shielding*, l'azione viene sostituita con quella imposta dall'ASM e inviata all'ambiente.

---

## 4. Contratto di Validazione Pydantic (`SanitiseResult`)

La risposta JSON del tool `sanitise_action` viene gestita in `core/formal_gate_node.py`: se contiene `"status": "error"` viene trattata subito come `ERROR`, altrimenti viene validata con il seguente modello:

```python
from typing import Any, Dict, Literal, Optional
from pydantic import BaseModel, Field

class SanitiseResult(BaseModel):
    verdict: Literal["APPROVED", "VIOLATION", "ERROR"]
    input_action: Optional[str] = None
    sanitised_action: Optional[str] = None
    feedback: str = ""
    raw_output: Optional[Dict[str, Any]] = Field(default_factory=dict)
```

Una risposta non conforme allo schema produce un verdetto `ERROR` (`Sanitise response schema error: ...`), gestito poi dalla `error_policy` del caso di studio.

---

## 5. Confronto Componenti

| Componente | Collocazione | Comunicazione | Contratto |
| :--- | :--- | :--- | :---: |
| **`PlannerNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **`FormalGateNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **`asmetas-formal-guard`** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Pydantic (`SanitiseResult`)** |
| **Server MCP dell'ambiente** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Schemi Tool MCP + `readOnlyHint`** |
