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
    FormalGate -->|"BYPASS (Tool read-only)"| Environment
    FormalGate -->|"ERROR + fail_safe → Azione sicura"| Environment
    FormalGate -->|"ERROR + fail_stop / azione non verificabile"| Stop(["Fine turno (azione bloccata)"])

    Environment -->|"Osservazione / Telemetria aggiornata"| Planner
```

> [!NOTE]
> Il diagramma mostra la modalità `sanitise`, usata dal veicolo. Nella modalità `submit`, usata dal pillbox, il gate invia l'azione al server MCP del caso di studio, che la verifica e la esegue: vedi [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

---

## 2. Struttura del Progetto: Core e Casi di Studio

Il codice è diviso tra un **motore generico**, indipendente dal dominio, e i **casi di studio** che lo specializzano:

```text
core/                         Motore di orchestrazione generico (indipendente dal dominio)
  agent_graph.py              Entrypoint: grafo LangGraph Planner -> Formal Gate -> Environment
  agent_state.py              Schema dello stato condiviso (AgentState)
  planner_node.py             Nodo LLM e routing del planner
  formal_gate_node.py         Verifica formale delle azioni via AsmetaS
  environment_node.py         Esecuzione delle azioni verificate sui tool MCP
  cli_formatter.py            Rendering terminale (Rich)
  config.py                   UseCaseConfig e caricamento del caso di studio
  mcp_utils.py                Helper per decodificare le risposte dei tool MCP
  mcp_server/
    asmetas_mcp_server.py     Adattatore MCP verso AsmetaS-web-service
enforcement/                  Framework di enforcement della modalità submit (esterno a LangGraph, senza dominio)
use_cases/
  vehicle/                    Emulatore dell'auto (caso di riferimento, modalità sanitise)
    config.py                 USE_CASE = UseCaseConfig(...)
    vehicle_mcp_server.py     Ambiente simulato esposto via MCP
  pillbox/                    Portapillole simulato (modalità submit)
resources/
  models/                     Modelli ASM, caricati su AsmetaS all'avvio
  libraries/                  Librerie ASM (StandardLibrary.asm)
```

Il caso di studio attivo viene scelto con la variabile d'ambiente `USE_CASE` (obbligatoria): `core/config.py` importa `use_cases/<USE_CASE>/config.py` e ne legge l'oggetto `USE_CASE`. Se la variabile manca o il caso non esiste, l'agente non parte e mostra l'elenco dei casi disponibili.

### 2.1 `UseCaseConfig` [`core/config.py`]
Tutto ciò che il motore deve sapere su un dominio specifico è racchiuso in una dataclass immutabile:

| Campo | Descrizione | Valore per `vehicle` |
| :--- | :--- | :--- |
| `asm_model_name` | Modello ASM registrato su AsmetaS. | `vehicleEnforcer.asm` |
| `asm_sources` | File di `resources/` caricati su AsmetaS all'avvio. | modello e `StandardLibrary.asm` |
| `environment_mcp_command` | Comando stdio del server MCP dell'ambiente. | `python use_cases/vehicle/vehicle_mcp_server.py` |
| `default_safe_action` | Azione forzata in modalità fail-safe; deve essere valida sia per l'ambiente sia per il dominio `inputAction` dell'ASM. | `IDLE` |
| `action_mapping` | Mappatura azioni ambiente → simboli ASM (invertita sulle azioni sanificate). | `{"KEEP": "IDLE"}` |
| `default_monitored_variables` | Valori di default delle variabili monitorate. | `{"rightLaneFree": "false"}` |
| `gate_policy` | `shielding` oppure `replan`. | `shielding` |
| `error_policy` | `fail_safe` oppure `fail_stop`. | `fail_safe` |
| `gate_mode` | `sanitise` oppure `submit`. | `sanitise` (default) |
| `max_steps_per_turn` | Limite di passi del Planner per turno. | `3` (default) |
| `planner_hints` | Istruzioni di dominio aggiunte al prompt del Planner. | vuoto (default) |

La modalità `submit` usa invece `submit_tool`, `submit_request_id_path`, `health_tool` e `decision_mapping`: vedi la [configurazione del pillbox](Preview-Based-Runtime-Enforcement).

---

## 3. Anatomia dei Nodi LangGraph

L'applicazione modella il ciclo decisionale tramite uno `StateGraph` di LangGraph, il cui stato condiviso è tipizzato da `AgentState` [`core/agent_state.py`]: messaggi della conversazione, azione candidata e sanificata, verdetto (`APPROVED`, `VIOLATION`, `ERROR`, `BYPASS`, più `SHIELDED`, `REPLAN`, `BLOCKED` in modalità `submit`) e feedback del gate, contatore `planner_steps` e flag `final_answer_only`. Lo stato viene ricreato a ogni richiesta dell'utente.

### 3.1 `PlannerNode` [`core/planner_node.py`]
* **Responsabilità**: Interagisce con l'operatore, mantiene il contesto conversazionale e formula l'azione candidata tramite tool-calling nativo.
* **Prompt di Sistema Generico**: Il prompt è generato da `build_default_system_prompt(tools)` e non contiene riferimenti a un dominio specifico. Include:
  - L'elenco dei tool scoperti dal server MCP dell'ambiente, con le rispettive descrizioni.
  - La priorità delle condizioni dichiarate dall'utente (es. stato di un sensore) rispetto alle letture precedenti.
  - La semantica dei marker del Formal Gate (`[FORMAL GATE: APPROVED]`, `[FORMAL GATE INTERVENTION - SHIELDING APPLIED]`), che sono l'unica fonte da cui l'LLM deve dedurre l'esito della verifica.
  - Il vincolo di **una sola tool call per risposta** e le regole anti-loop.
  - Supporta override esterno tramite variabile d'ambiente `SYSTEM_PROMPT`.
* **Limite di passi per turno**: `max_steps_per_turn` del caso di studio (default 3). Raggiunto il limite, l'LLM viene invocato con `tool_choice="none"` e può solo produrre la risposta finale; questo previene loop infiniti e re-planning senza fine.
* **Routing condizionale**: `planner_router` invia al `formal_gate` se l'ultimo messaggio contiene una `tool_call` e il limite non è superato; altrimenti termina il turno su `END`.

### 3.2 `FormalGateNode` [`core/formal_gate_node.py`]
* **Responsabilità**: È il cuore della verifica formale. Valuta deterministicamente ogni azione proposta rispetto al modello ASM in esecuzione su AsmetaS.
* **Fail-closed**: ogni tool call passa dal gate, **a meno che il tool non sia dichiarato read-only**. Un tool attuativo privo di un argomento d'azione (`inputAction`, `action`, `command`, `operation`) non può essere verificato dall'ASM e viene **bloccato** con verdetto `ERROR`.
* **Bypass dei tool read-only**: un tool salta la verifica (verdetto `BYPASS`) solo se:
  - il server MCP lo annota con `ToolAnnotations(readOnlyHint=True)`, oppure
  - è elencato nella variabile d'ambiente `READ_ONLY_TOOLS` (per server MCP privi dell'annotazione).

  Le vecchie euristiche sui nomi (`get_`, `_telemetry`, ...) sono state rimosse.
* **Agnosticità rispetto al Dominio**:
  - Non contiene assunzioni, stringhe o regex specifiche dell'ambiente.
  - Estrae le variabili monitorate dai `tool_args`: l'argomento d'azione diventa `inputAction`, gli altri argomenti primitivi vengono normalizzati da `snake_case` a `camelCase` (es. `right_lane_free` $\rightarrow$ `rightLaneFree`); in fallback cerca assegnazioni `var=val` nei messaggi e infine applica i default del caso di studio.
  - Applica l'`action_mapping` del caso di studio (es. `KEEP` $\rightarrow$ `IDLE`) e lo inverte sull'azione sanificata.
* **Una sola azione per risposta**: se l'LLM propone più tool call nello stesso messaggio, viene valutata solo la prima; le altre ricevono un `ToolMessage` di errore.
* **Policy di Sicurezza Applicabili**:
  1. **Shielding (Default)**: In caso di `VIOLATION`, sostituisce deterministicamente l'azione proposta con quella calcolata dal modello ASM (es. `LANE_RIGHT`) e la inoltra all'ambiente.
  2. **Re-plan**: Rimanda la violazione come messaggio di errore all'LLM, costringendolo a formulare una nuova strategia (i tentativi sono limitati da `max_steps_per_turn`).
  3. **Fail-Safe / Fail-Stop**: In caso di errore di connessione o crash del server formale, `fail_safe` converte il verdetto in `VIOLATION` con l'azione `default_safe_action` (per il veicolo `IDLE`), mentre `fail_stop` blocca l'azione e termina il turno.

### 3.3 `EnvironmentNode` [`core/environment_node.py`]
* **Responsabilità**: Esegue sul server MCP dell'ambiente **solo l'azione valutata dal gate** (sanificata o originale), mai altre tool call dello stesso messaggio.
* **Esplicitazione del verdetto**: antepone al risultato dell'ambiente il marker `[FORMAL GATE: APPROVED]` oppure, in caso di shielding, un blocco `[FORMAL GATE INTERVENTION - SHIELDING APPLIED]` con azione originale, azione eseguita e motivazione. In questo modo il Planner non deve mai dedurre l'intervento del gate.
* **Ritorno al Planner**: Una volta eseguita l'azione, il flusso torna al `PlannerNode` affinché l'LLM sintetizzi una spiegazione chiara all'utente.

### 3.4 Routing dopo il Gate [`core/agent_graph.py`]
| Verdetto | Policy | Destinazione |
| :--- | :--- | :--- |
| `APPROVED`, `BYPASS` | qualsiasi | `environment` |
| `VIOLATION` | `shielding` | `environment` (azione sanificata) |
| `VIOLATION` | `replan` | `planner` |
| `ERROR` | `fail_stop` / azione non verificabile | `END` |

In modalità `submit` il server ha già eseguito l'azione, quindi solo le letture (`BYPASS`) vanno a `environment`. `APPROVED`, `SHIELDED`, `REPLAN` e `BLOCKED` tornano a `planner`; dopo `BLOCKED` il Planner può solo rispondere. `ERROR` termina il turno.

---

## 4. Disaccoppiamento della UI: `cli_formatter.py`

Per preservare il principio di singola responsabilità (*Separation of Concerns*), la formattazione terminale e la gestione visiva sono interamente isolate in [`core/cli_formatter.py`]:
* **Incapsulamento di Rich**: Tutta la logica di stile, colori, pannelli, tabelle, markdown e spinner risiede in questo modulo.
* **Rendering dello Step**: `print_step_update(step_data)` visualizza in tempo reale le proposte del planner, i verdetti del formal gate (`APPROVED` in verde, `VIOLATION` in giallo, `ERROR` in rosso, `BYPASS` in grigio) e i log dell'attuatore.
* **Astrazione del testo**: `extract_text_content()` estrae pulitamente il testo escludendo firme o metadati interni dei vari provider LLM.

---
