# Architettura & Framework

Questa pagina descrive nel dettaglio l'architettura logica e software di **agentic-mcp-framework**, analizzando come l'orchestrazione a stati di **LangGraph** si integri con il **Model Context Protocol (MCP)** e la verifica formale deterministica a runtime.

---

## 1. Visione d'Insieme: Il Pattern Neuro-Simbolico

I modelli linguistici di grandi dimensioni (LLM) sono potenti per il ragionamento ad alto livello, la comprensione delle intenzioni umane e la decomposizione di compiti, ma sono intrinsecamente **probabilistici**: possono allucinare, violare vincoli e non offrono garanzie matematiche di correttezza.

Nelle applicazioni mission-critical (guida autonoma, robotica medica, sistemi industriali), l'attuazione diretta da parte di un LLM è inaccettabile.

**agentic-mcp-framework** risolve questa sfida implementando un'architettura **neuro-simbolica**:
* **Componente Neurale (Probabilistica)**: l'LLM opera come *Planner*, comprendendo l'utente e pianificando azioni.
* **Componente Simbolica (Deterministica)**: il *Formal Gate* intercetta ogni azione proposta prima dell'esecuzione fisica e la sottopone alla verifica formale di una specifica ASM (**Abstract State Machine**) tramite **AsmetaS**.

```mermaid
flowchart TD
    User(["👤 Operatore via Chat"]) -->|"Richiesta in linguaggio naturale"| Planner["1. PlannerNode (LLM Gemini)"]
    
    Planner -->|"Risposta testuale esplicativa"| User
    Planner -->|"Azione proposta (Candidate Tool Call)"| FormalGate["2. FormalGateNode (Runtime Verifier)"]

    FormalGate -->|"APPROVED (Conforme)"| Environment["3. EnvironmentNode (MCP Dispatcher)"]
    FormalGate -->|"VIOLATION (Formal Shielding)"| Environment
    FormalGate -.->|"VIOLATION (Policy Re-plan)"| Planner
    FormalGate -->|"BYPASS (Read-only / Percezione)"| Environment
    FormalGate -->|"ERROR / Offline (Fail-safe)"| SafeAction["⚠️ Forzatura Azione Sicura (STOP)"]

    Environment -->|"Osservazione / Telemetria aggiornata"| Planner
```

---

## 2. Anatomia dei Nodi LangGraph

L'applicazione modella il ciclo decisionale tramite uno `StateGraph` di LangGraph, il cui stato condiviso è tipizzato da `AgentState` [`agent/agent_state.py`].

### 2.1 `PlannerNode` [`agent/planner_node.py`]
* **Responsabilità**: Interagisce con l'operatore, mantiene il contesto conversazionale e formula l'azione candidata tramite tool-calling nativo.
* **Prompt di Sistema Dinamico**: Il prompt non è hardcodato nell'orchestrazione generale, ma è generato dinamicamente dal metodo `build_default_system_prompt(tools)` del nodo stesso. Include:
  - L'elenco contestuale dei tool a disposizione (`execute_vehicle_action`, `get_vehicle_telemetry`, ecc.).
  - Le istruzioni per la gestione dei parametri numerici (es. `speed_delta=10`).
  - La consapevolezza dei vincoli del formal gate e delle letture sensoriali (es. `right_lane_free`).
  - Supporta override esterno tramite variabile d'ambiente `SYSTEM_PROMPT`.
* **Routing condizionale**: `planner_router` ispeziona l'output dell'LLM: se è presente una `tool_call` la invia al `formal_gate`; se è una risposta testuale finale, termina il turno su `END`.

### 2.2 `FormalGateNode` [`agent/formal_gate_node.py`]
* **Responsabilità**: È il cuore della verifica formale. Valuta deterministicamente ogni azione proposta rispetto al modello ASM caricato nel server AsmetaS.
* **Agnosticità rispetto al Dominio**:
  - Non contiene assunzioni, stringhe o regex specifiche dell'ambiente (nessun accoppiamento con l'automotive).
  - Estrae in modo generico le variabili da `tool_args` e da `state["monitored_variables"]`, normalizzandole automaticamente da `snake_case` a `camelCase` (es. `right_lane_free` $\rightarrow$ `rightLaneFree`).
  - Applica mapping configurabili tra azioni dell'ambiente e simboli formali (es. `{"KEEP": "IDLE"}`).
* **Meccanismo di Bypass**:
  - I tool di percezione/lettura (prefissi `get_`, `read_`, `query_`, `list_` o suffissi `_telemetry`, `_status`) vengono identificati automaticamente e bypassano il controllo formale con verdetto `BYPASS`.
* **Policy di Sicurezza Applicabili**:
  1. **Shielding (Default)**: In caso di `VIOLATION`, sostituisce deterministicamente l'azione proposta con quella sicura calcolata dal modello ASM (es. `LANE_RIGHT`) e la inoltra all'ambiente.
  2. **Re-plan**: Rimanda la violazione come messaggio di errore all'LLM, costringendolo a formulare una nuova strategia.
  3. **Fail-Safe / Fail-Stop**: In caso di errore di connessione o crash del server formale, applica un'azione protetta di default (es. `STOP`) o arresta l'esecuzione.

### 2.3 `EnvironmentNode` [`agent/environment_node.py`]
* **Responsabilità**: Invia l'azione validata (o sanificata) al relativo server MCP dell'ambiente (es. `VehicleActuatorEnvironment`).
* **Audit Trail**: Registra l'esito formale, le variabili monitorate e la risposta fisica dell'ambiente nello storico `action_history` di `AgentState`.
* **Ritorno al Planner**: Una volta eseguita l'azione, il flusso torna al `PlannerNode` affinché l'LLM possa sintetizzare una spiegazione chiara all'utente, evidenziando se l'azione è stata eseguita inalterata o sanificata dal Gate.

---

## 3. Disaccoppiamento della UI: `cli_formatter.py`

Per preservare il principio di singola responsabilità (*Separation of Concerns*), la formattazione terminale e la gestione visiva sono interamente isolate in [`agent/cli_formatter.py`]:
* **Incapsulamento di Rich**: Tutta la logica di stile, colori, pannelli, tabelle, markdown e spinner risiede in questo modulo.
* **Rendering dello Step**: `print_step_update(step_data)` visualizza in tempo reale le proposte del planner, i verdetti del formal gate (`APPROVED` in verde, `VIOLATION` in giallo, `ERROR` in rosso, `BYPASS` in grigio) e i log dell'attuatore.
* **Astrazione del testo**: `extract_text_content()` estrae pulitamente il testo escludendo firme o metadati interni dei vari provider LLM.

---

## 4. Pagine Correlate nella Wiki
* [Federazione A2A e Contratti](Federazione-A2A-e-Contratti) - Approfondimento sui contratti `agent-card.json` e protocollo MCP.
* [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS) - Teoria delle Abstract State Machines e funzionamento di AsmetaS.
* [Integrazioni](Integrazioni) - Guida ai server MCP e aggiunta di nuovi target system.
* [Esempi - Veicolo](Esempi-‐-Veicolo) - Tracce di esecuzione e collaudo pratico.