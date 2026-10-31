# Preview-Based Runtime Enforcement

> [!NOTE]
> **Stato: implementato** sul branch `feat/implement-pga-architecture`, caso di studio `use_cases/pillbox/`. Manca solo la prova in chat del conflitto sull'azione residua, in attesa di finestre cliniche più strette (vedi sezione 8).

Il componente estende il Formal Gate con una verifica **controfattuale**. Quando l'enforcer corregge un'azione dell'agente, la correzione e il resto del piano vengono simulati su un **gemello isolato** del sistema. La correzione viene eseguita sul sistema reale solo se:
- l'esito della simulazione è `COMPATIBLE`;
- lo stato reale non è cambiato nel frattempo.

In tutti gli altri casi l'agente deve ripianificare.

**Principio guida:** tutte le decisioni di safety stanno nei modelli ASM. Python si limita ad avviare le sessioni su AsmetaS-web-service, eseguire i passi, passare gli output di un modello come input di un altro e controllare che richieste, comandi e conferme corrispondano. Non si usa AsmetaComp.

---

## 1. Parallelismo con il caso d'uso Veicolo

| Ruolo | Veicolo (`sanitise`) | Pillbox (`submit`) |
| :--- | :--- | :--- |
| Server MCP dell'ambiente | `vehicle_mcp_server.py` | `use_cases/pillbox/mcp_server.py` (contiene il framework di enforcement) |
| Tool attuativo | `execute_vehicle_action` | `submit_plan` (unico ammesso) |
| Tool di sola lettura (`readOnlyHint`) | `get_vehicle_telemetry` | `get_system_state`, `get_plan_status` |
| Chi decide | `SafetyEnforcerModel.asm` | `scheduler.asm` + `PreviewCoordinator.asm` |
| Stato su cui si ragiona | **dichiarato** dal Planner | **letto** dal pillbox simulato (`pillboxDevice.asm`) |
| Cosa viene verificato | un'azione | la prima azione e, se va corretta, anche il resto del piano sul gemello |
| Chi esegue | il nodo Environment, dopo il gate | il server MCP stesso, con conferma (ACK) del pillbox |
| Esiti | `APPROVED` / `VIOLATION` (shielding) | `ALLOW` / `REPLACE` / `REPLAN` / `BLOCK` |
| Errore del verificatore | `fail_safe` → `default_safe_action`, oppure `fail_stop` | fine turno, nessuna azione di ripiego |

Corrispondenza degli esiti nel grafo (`decision_mapping` in `use_cases/pillbox/config.py`):

| Scheduler | Formal Gate | Cosa succede |
| :--- | :--- | :--- |
| `ALLOW` | `APPROVED` | azione eseguita così com'è; il Planner prosegue |
| `REPLACE` | `SHIELDED` | eseguita la versione corretta (es. 17:30 → 17:00); il Planner prosegue |
| `REPLAN` | `REPLAN` | nulla eseguito; il Planner riceve il motivo e ripianifica |
| `BLOCK` | `BLOCKED` | nulla eseguito; il Planner può solo spiegare all'utente, senza tool |

### Lo stesso scenario nei due mondi

**Veicolo**, utente: *"spostati a destra"*. Il Planner propone `LANE_RIGHT` con `right_lane_free=false`, l'ASM risponde `IDLE` e l'Environment esegue `IDLE`. Il passo è uno solo e l'ASM non sa cosa succederà dopo.

**Pillbox**, utente: *"sposta il sumatriptan delle 12:10 alle 17:30, poi la seconda dose alle 18:20"*:
1. il Planner legge `get_system_state`: `compartment2 = [730, 1140]`, versione 0;
2. invia `submit_plan` con due azioni: dose 0 → 1050 e dose 1 → 1100;
3. lo scheduler vede che 1050 è troppo vicino a 1140 (gap minimo 120) e propone la correzione 1020;
4. sul **gemello** si eseguono la correzione e l'azione residua: `[1020, 1100]` ha un gap di 80 < 120;
5. il coordinatore risponde `CONFLICT` → `REPLAN` con motivo `PREVIEW_CONFLICT_REASON`. Sul pillbox reale non è stato scritto nulla.

Senza la seconda azione il preview sarebbe `COMPATIBLE`: la correzione 1020 viene eseguita e confermata (`REPLACE`).

---

## 2. Architettura

```
core/ (LangGraph)                        use_cases/pillbox/mcp_server.py (processo separato)
  Planner ──► Formal Gate ── MCP stdio ──► enforcement/mcp_facade.py
     ▲             │  (sessione persistente)       │
     └─────────────┘                         enforcement/gateway.py
                                                   │
                                     enforcement/preview_orchestrator.py
                                                   │
                                      enforcement/rest_client.py ── HTTP ──► AsmetaS-web-service
```

Il framework di enforcement è **esterno a LangGraph**: gira nel processo del server MCP del caso di studio. L'agente mantiene con quel server **una sola sessione MCP** per tutta la chat, perché il server tiene in memoria il pillbox simulato e lo stato dell'enforcement.

### Cartelle

| Cartella | Contenuto |
| :--- | :--- |
| `resources/models/` | `scheduler.asm`, `PreviewCoordinator.asm`, `pillboxDevice.asm`, `configurationMgr.asm`, `knowledge.asm` |
| `resources/libraries/` | `StandardLibrary.asm` |
| `enforcement/` | framework generico, senza dominio (derivato dal prototipo `PGA_Simple`) |
| `use_cases/pillbox/` | `binding.py` (traduzione da/verso gli I/O ASM), `enforcement.json`, `wiring.py`, `mcp_server.py`, `run_scenario.py`, `config.py`, `scenarios/` |

### Moduli di `enforcement/`

| Modulo | Ruolo |
| :--- | :--- |
| `rest_client.py` | client REST multi-sessione; chiude solo le proprie sessioni; nessun retry delle scritture |
| `asm_runtime.py` | ciclo di vita delle sessioni; ricostruzione del gemello rigiocando la storia degli input del live, con controllo che lo stato coincida |
| `preview_orchestrator.py` | esegue correzione + azioni residue sul gemello e chiama il coordinatore dopo ogni passo |
| `gateway.py` | richiesta → scheduler → preview → commit sul live → ACK |
| `deploy.py` | carica sul web service i modelli elencati in `enforcement.json` |
| `mcp_facade.py` | tool MCP `get_system_state`, `get_plan_status` (sola lettura) e `submit_plan` |
| `contracts.py` | tipi condivisi e protocollo `ModelBinding` |

### Ruolo dei modelli

| Modello | Sessione | Ruolo |
| :--- | :--- | :--- |
| `pillboxDevice.asm` | live (per tutta la chat) + gemello (per ogni preview) | il portapillole simulato: applica i comandi e li conferma |
| `scheduler.asm` | una, per tutta la chat | l'enforcer: valida la richiesta, cerca la correzione, chiede il preview, emette il comando, attende l'ACK |
| `PreviewCoordinator.asm` | una per ogni preview | giudica il piano simulato: `COMPATIBLE` / `CONFLICT` / `UNKNOWN` |
| `configurationMgr.asm` | una, per tutta la chat | aggiornato con lo stato live all'avvio e dopo ogni commit |
| `knowledge.asm` | nessuna (modulo importato) | dati del dominio (farmaci, interferenze), importato da scheduler, coordinatore e `configurationMgr` |

`pillbox.asm` è stato rinominato `pillboxDevice.asm` perché AsmetaS-web-service contiene già un modello con quel nome.

---

## 3. Flusso di una richiesta (`gateway.submit_plan`)

1. **Validazione** del piano (pydantic + `binding.validate_plan`). Un `request_id` già usato con lo stesso piano restituisce il risultato precedente, mai un secondo commit.
2. **Snapshot** del live: stato + storia degli input.
3. **Passo dello scheduler** con la prima azione. In ordine, lo scheduler controlla:
   - dose esistente, altrimenti `BLOCK INVALID_TARGET`;
   - `expected_version` uguale alla versione live, altrimenti `REPLAN STALE_STATE`;
   - finestra dei goal coerente, altrimenti `BLOCK INVALID_WINDOW`;
   - orario ammissibile → comando diretto (`ALLOW`, **senza preview**);
   - altrimenti cerca l'orario ammissibile più vicino: se non esiste `REPLAN NO_LOCAL_REPAIR`, se esiste chiede il preview.
4. **Preview** (solo per una correzione):
   - nuova sessione di `pillboxDevice.asm`, ricostruita rigiocando la storia del live; si verifica che lo stato coincida;
   - nuova sessione di `PreviewCoordinator.asm`: `begin`, poi per ogni azione (correzione + residue) un passo sul gemello e un `inspect`, infine `finalize` con i goal;
   - le due sessioni vengono chiuse; il live non viene mai toccato.
5. **Secondo passo dello scheduler** con l'esito del preview: con `COMPATIBLE` e versione invariata emette il comando, altrimenti `REPLAN` (`PREVIEW_CONFLICT_REASON` o `PREVIEW_UNAVAILABLE`).
6. **Controlli prima del commit**, tutti in Python:
   - identificativo e versione di base del comando sono quelli della richiesta;
   - il comando è esattamente l'azione valutata (o la correzione validata dal preview);
   - lo stato live non è cambiato dallo snapshot.
7. **Commit e ACK:** passo del live con il comando, poi passo dello scheduler con lo stato aggiornato. Decisione finale e conferma del pillbox devono concordare.

Si esegue **solo la prima azione** del piano (originale o corretta). Le azioni successive servono solo al preview; per eseguirle il Planner rilegge lo stato e le reinvia.

Qualsiasi incoerenza o errore di AsmetaS non è un verdetto ASM: il gateway risponde `recovery_required` e rifiuta ogni altra scrittura fino al riavvio del server MCP.

---

## 4. Il grafo dell'agente

Il grafo resta quello del veicolo: **Planner → Formal Gate → (Environment) → Planner**. Cambia solo il comportamento del gate, scelto da `gate_mode` in `UseCaseConfig`.

```mermaid
flowchart LR
    Start([Messaggio utente]) --> Planner
    Planner -->|tool proposto| Gate[Formal Gate]
    Planner -->|risposta| End([Fine turno])
    Gate -->|BYPASS: sola lettura| Env[Environment]
    Env --> Planner
    Gate -->|APPROVED / SHIELDED / REPLAN| Planner
    Gate -->|BLOCKED: solo risposta| Planner
    Gate -->|ERROR| End
```

Corrispondenza con le fasi del layer agentico del documento guida:

| Fase | Dove avviene | Dettaglio |
| :--- | :--- | :--- |
| `load_context` | Planner + `get_system_state` | lettura dello stato, bypass del gate (`readOnlyHint`) |
| `plan` | Planner (Gemini) | costruisce `submit_plan` con `expected_version`, azioni e goal |
| `submit` | Formal Gate | assegna un `request_id` nuovo e chiama `submit_plan` sulla sessione persistente |
| `route` | router del gate | mappa la decisione con `decision_mapping` |
| `advance` / `replan` | Planner | dopo `APPROVED`/`SHIELDED` rilegge lo stato e invia l'azione successiva; dopo `REPLAN` ripianifica con il motivo; al massimo `max_steps_per_turn` (6) passi per turno |
| `respond` | Planner | risposta finale; dopo `BLOCKED` è l'unica cosa ammessa (`final_answer_only`) |

Regole fail-closed della modalità `submit`:
- l'unico tool attuativo ammesso è `submit_tool`; ogni altro tool non di sola lettura termina il turno con `ERROR`;
- il `request_id` lo assegna il gate, mai l'LLM;
- piano malformato (`invalid_request`) → `REPLAN`;
- `recovery_required`, decisione non mappata o errore di trasporto → `ERROR`, fine turno, nessuna azione di ripiego.

### Configurazione (`use_cases/pillbox/config.py`)

```python
USE_CASE = UseCaseConfig(
    environment_mcp_command=[sys.executable, str(USE_CASE_DIR / "mcp_server.py")],
    gate_mode="submit",
    submit_tool="submit_plan",
    submit_request_id_path="submission.request_id",
    health_tool="get_system_state",
    decision_mapping={"ALLOW": "APPROVED", "REPLACE": "SHIELDED", "REPLAN": "REPLAN", "BLOCK": "BLOCKED"},
    max_steps_per_turn=6,
    planner_hints=PLANNER_HINTS,
)
```

`PLANNER_HINTS` contiene le istruzioni di dominio per il Planner: nomi dei farmaci, orari in minuti, i soli quattro campi di `submission`, `goals` validi solo per la prima azione, divieto di spezzare un piano dopo `PREVIEW_CONFLICT_REASON`, glossario dei motivi. Sono nate dalle prove con Gemini, che tendeva a riusare i goal, inventare motivi o aggiungere campi.

---

## 5. Avvio e fail-fast

`USE_CASE=pillbox` nel `.env`, poi `python core/agent_graph.py`. Il server MCP, prima di servire richieste:
1. carica i modelli e le librerie elencati in `enforcement.json` (sezione `asmeta`):
   - server senza sessioni attive → li carica tutti, sostituendo i file omonimi;
   - server con sessioni attive → solo quelli mancanti, con un avviso per quelli esistenti;
   - `StandardLibrary.asm` va **tra i modelli**, perché i modelli la importano dalla propria cartella;
2. inizializza il gateway: sessioni live, `configurationMgr` e scheduler, con il primo passo.

Se un passo fallisce il server termina, l'agente non riceve i tool e la chat non parte. L'agente verifica poi che `submit_plan` esista e che `get_system_state` sia di sola lettura e risponda.

Il server riceve l'indirizzo di AsmetaS da `ASMETAS_URL`, passata esplicitamente da `_build_mcp_config`.

---

## 6. Esperimenti senza agente

Gli stessi piani possono essere eseguiti senza LLM, ognuno su un pillbox nuovo:

```bash
python use_cases/pillbox/run_scenario.py deploy      # carica i modelli (server libero)
python use_cases/pillbox/run_scenario.py run use_cases/pillbox/scenarios/compatible_repair.json
```

Setup comune: `compartment1 = [360]` (fosamax), `compartment2 = [730, 1140]` (sumatriptan), ora di sistema 350, versione 0. Gap minimi: 360 tra farmaci diversi e tra dosi di fosamax, 120 tra due dosi di sumatriptan.

| Scenario | Piano su `compartment2` | Esito atteso |
| :--- | :--- | :--- |
| `compatible_repair` | dose 0 → 1050 | `REPLACE`: corretta a 1020 ed eseguita |
| `residual_conflict` | dose 0 → 1050, dose 1 → 1100 | `REPLAN PREVIEW_CONFLICT_REASON` |
| `transient_conflict` | come sopra, poi dose 1 → 1140 | `REPLAN`: lo stato finale è sicuro, ma la violazione intermedia resta registrata |
| `compatible_residual` | dose 0 → 1050, dose 1 → 1160 | `REPLACE`: 1160 − 1020 = 140 ≥ 120 |

---

## 7. Prove in chat (Gemini)

| Prova | Esito |
| :--- | :--- |
| Piano con azione residua compatibile | `SHIELDED` (1020), rilettura dello stato, poi `APPROVED` per la seconda dose |
| Finestra impossibile (disponibile dalle 20, scadenza alle 15) | `BLOCKED INVALID_WINDOW`; il Planner spiega senza altre azioni |
| Stato persistente tra i turni | versione e schedule restano aggiornati nei turni successivi |
| Veicolo | invariato (`APPROVED` e shielding) |
| Conflitto sull'azione residua | **in sospeso**: vedi sezione 8 |

---

## 8. Limiti noti e questioni aperte

- **Tempo della correzione:** lo scheduler cerca l'orario più vicino con un `choose` annidato, il cui costo cresce con il quadrato dell'ampiezza della finestra clinica della dose. Con `[0, 1439]` (fosamax e seconda dose del sumatriptan) un passo ha richiesto circa 95 s, oltre il timeout di 30 s per chiamata, e il gateway risponde `recovery_required`. Con la finestra `[960, 1080]` della prima dose del sumatriptan il problema non si presenta. Chiesto alla professoressa se `[0, 1439]` sia voluto.
- **Gateway bloccato dopo un errore:** dopo `recovery_required` ogni scrittura è rifiutata fino al riavvio del server MCP.
- **Stato azzerato al riavvio:** il pillbox simulato vive nel processo del server MCP; riavviando l'agente si riparte dalla versione 0.
- **Replay completo a ogni preview:** il gemello rigioca tutta la storia del live (limite di 1000 passi). Va bene per gli esperimenti, non per sessioni lunghe.
- **Hash dei sorgenti:** il controllo che i modelli non cambino durante l'esecuzione copre `resources/models/`, non le librerie.
- **Piano spezzato:** che il Planner non spezzi un piano dopo `PREVIEW_CONFLICT_REASON` è garantito solo dalle istruzioni, non dal server.

---

## 9. Storia delle scelte

- **Design iniziale (superato):** coordinatore tradotto in Python e gemello in memoria dietro un'interfaccia `PreviewSystem`, con un nodo `preview_gate` in LangGraph.
- **Indicazioni della professoressa (ottobre 2026):**
  - procedere in modo incrementale;
  - logica tutta negli ASM, Python solo orchestratore, nessun AsmetaComp; prototipo di riferimento `PGA_Simple`;
  - Formal Gate come nodo LangGraph che parla con il server MCP, enforcement esterno a LangGraph;
  - modelli in `resources/` con un file di configurazione, come in `medicine_reminder_example` di AsmetaS-web-service;
  - mantenere l'esecutore di scenari JSON per gli esperimenti.
- **Implementazione:** fasi 0-4 del branch `feat/implement-pga-architecture` (regole del progetto, import del prototipo, server MCP, gate in modalità `submit`, prove in chat).
