# Architettura di Integrazione MCP e Schema Enforcement

Questa pagina descrive come il framework implementa la comunicazione tra l'orchestrazione stocastica (*LangGraph*) e i servizi deterministici esterni, sfruttando **MCP (Model Context Protocol)** come livello di trasporto su `stdio` e modelli **Pydantic** per lo *schema enforcement* e la governance a runtime.

---

## 1. Mappa dei Protocolli e Architettura

L'architettura separa nettamente l'orchestrazione interna (*in-process*) dalla comunicazione verso i moduli esterni ed esecutivi (*out-of-process*):

```mermaid
flowchart TD
    subgraph Cloud["External API Layer"]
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

    subgraph MCPSubprocesses["Server MCP Esterni (stdio Subprocesses)"]
        AsmetaS["AsmetaSEnforcerGuard<br/><code>SanitiseContractResult (Pydantic)</code>"]
        Actuator["EnvironmentToolsServer<br/><code>MCP Tool Schemas</code>"]
    end

    Gate <-->|"MCP via stdio (sanitise_action)"| AsmetaS
    EnvNode <-->|"MCP via stdio (execution tools)"| Actuator

    subgraph BackendRuntime["Java Backend"]
        AsmetaSServer["AsmetaS Web Service"]
    end

    AsmetaS <-->|"HTTP / REST"| AsmetaSServer
```

---

## 2. Come Funziona l'Integrazione MCP e la Governance

MCP agisce come protocollo standardizzato di comunicazione **Agent-to-Tool** (Orchestratore $\rightarrow$ Servizio di Validazione / Strumento). L'infrastruttura si articola su tre livelli:

1. **Trasporto (JSON-RPC 2.0 su `stdio`)**: gestisce il passaggio di messaggi tra il processo principale e i server MCP esterni come sottoprocessi isolati, garantendo l'isolamento dei guasti (*fault isolation*).
2. **Messaggistica (Protocollo MCP)**: espone e invoca le capacità di validazione formale e gli strumenti dell'ambiente mediante le primitive standard `tools/list` e `tools/call`.
3. **Governance e Schema Enforcement (Pydantic)**: la correttezza strutturale delle risposte restituite dal motore formale viene convalidata a runtime tramite modelli Pydantic (`SanitiseContractResult`), vincolando la tassonomia dei verdetti (`APPROVED`, `VIOLATION`, `ERROR`) ed evitando eccezioni non gestite nel grafo.

---

## 3. Flusso di Esecuzione in 3 Passi

1. **Inizializzazione e Discovery MCP**: all'avvio, l'host LangGraph avvia i server MCP come processi figli e interroga l'endpoint `tools/list` per verificare la presenza dello strumento di sanitizzazione (`sanitise_action`).
2. **Intercettazione e Sanitizzazione a Runtime**:
   - L'LLM nel `PlannerNode` propone un'azione candidata (*tool call*).
   - Il `FormalGateNode` intercetta la proposta, sospende l'esecuzione fisica e la invia ad AsmetaS via MCP (`sanitise_action`).
   - Il simulatore ASM valuta la transizione e restituisce il verdetto validato dallo schema Pydantic.
3. **Esecuzione o Re-planning / Shielding**:
   - Se il verdetto è `APPROVED` (o sanificato), l'azione viene inoltrata all'`EnvironmentNode` per l'attuazione.
   - Se il verdetto è `VIOLATION` in politica di *Re-plan*, la richiesta viene bloccata e il report di errore formale viene reiniettato nel contesto dell'LLM.
   - Se la politica è *Shielding*, l'azione viene sostituita dall'operazione sicura di fallback e inviata all'ambiente.

---

## 4. Contratto di Validazione Pydantic (`SanitiseContractResult`)

La risposta JSON restituita dal server MCP viene validata a runtime mediante il seguente modello Pydantic:

```python
from typing import Literal, Optional, Dict, Any
from pydantic import BaseModel

class SanitiseContractResult(BaseModel):
    status: Literal["success", "error"]
    verdict: Literal["APPROVED", "VIOLATION", "ERROR"]
    input_action: Optional[str] = None
    sanitised_action: str
    feedback: str
    raw_output: Optional[Dict[str, Any]] = None
```

---

## 5. Confronto Componenti

| Componente | Collocazione | Comunicazione | Contratto / Governance |
| :--- | :--- | :--- | :---: |
| **`PlannerNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **`FormalGateNode`** | In-Process (Python) | Memoria RAM (`AgentState`) | N/A (State Schema) |
| **`AsmetaSEnforcerGuard`** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Pydantic (`SanitiseContractResult`)** |
| **`EnvironmentToolsServer`** | Out-of-Process (Subprocess) | MCP (JSON-RPC su `stdio`) | **✅ Schemi Tool MCP (Pydantic / JSON Schema)** |