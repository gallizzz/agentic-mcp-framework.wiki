# Preview-Based Runtime Enforcement

> [!NOTE]
> **Stato: in progettazione.** Questa pagina descrive il componente come è stato proposto, non ancora implementato. Le decisioni ancora aperte sono elencate in fondo.

Il componente estende il Formal Gate con una verifica **controfattuale**. Prima di toccare il sistema reale, la riparazione proposta dall'agente viene simulata su un **gemello isolato** (*preview twin*). Viene poi **committata sul sistema live solo se** l'esito è `COMPATIBLE` **e** la versione dello schedule live non è cambiata nel frattempo. In tutti gli altri casi si fa **replan**.

Modelli ASM di riferimento (fuori da questo repository, in `AgenticPillbox/PGA_version`):
- **`PreviewCoordinator.asm`**: verifica ogni passo del piano simulato e restituisce `COMPATIBLE` / `CONFLICT` / `UNKNOWN`.
- **`pillboxPreview.asm`**: il gemello. Del suo comportamento interessa solo il ramo dei comandi dell'agente (`r_checkTimeUpdates` con `previewAgentUpdate` e `r_AdvanceScheduleVersion`).

---

## 1. Parallelismo con il caso d'uso Veicolo

Il veicolo oggi verifica **un'azione alla volta** sullo stato dichiarato. Il preview verifica **un piano intero su una copia** e poi controlla che il sistema reale non sia cambiato.

| Ruolo | Veicolo (oggi) | Pillbox con preview |
| :--- | :--- | :--- |
| Sistema reale (MCP ambiente) | `vehicle_mcp_server.py` | `pillbox_mcp_server.py` |
| Tool attuatore, passa dal gate | `execute_vehicle_action(action, …)` | `reschedule_dose(compartment, dose_index, new_time, command_id, base_version)` |
| Tool di sola lettura (`readOnlyHint`) | `get_vehicle_telemetry` | `get_schedule` (orari, `drug_index`, `schedule_version`) |
| Modello che decide | `SafetyEnforcerModel.asm` su AsmetaS | `PreviewCoordinator` (tradotto in Python) |
| Su quale stato ragiona | stato **dichiarato** dal Planner (`right_lane_free=false`) | stato **simulato** dal gemello, a partire da uno snapshot **letto** dal sistema reale |
| Cosa viene verificato | 1 azione | la riparazione + i passi successivi del piano |
| Risposta | `outAction` → `APPROVED` / `VIOLATION` | `COMPATIBLE` / `CONFLICT` / `UNKNOWN` |
| Se non va bene | **shielding** (si esegue l'azione corretta) o replan | sempre **replan**: non esiste un piano "corretto" da sostituire |
| Verificatore non disponibile | `fail_safe` → `default_safe_action` (`IDLE`) | `UNKNOWN` → replan, non si committa nulla |
| Controllo prima di eseguire | nessuno | la `schedule_version` live deve essere quella dello snapshot |

### Lo stesso scenario nei due mondi

**Veicolo**, utente: *"spostati a destra"*
1. Il Planner propone `execute_vehicle_action(action="LANE_RIGHT", right_lane_free=false)`.
2. Il Formal Gate manda ad AsmetaS `inputAction=LANE_RIGHT, rightLaneFree=false`.
3. L'ASM risponde `outAction=IDLE`, quindi `VIOLATION`.
4. Con `shielding`, l'Environment esegue `IDLE` al posto di `LANE_RIGHT`.

Il passo è uno solo e l'ASM non sa cosa succederà dopo.

**Pillbox**, utente: *"sposta il sumatriptan delle 12:10 alle 17:00"*
1. Il Planner propone la riparazione `compartment2, dose 0 → 1020` e il piano successivo `compartment2, dose 1 → 1100`.
2. Il preview gate legge `get_schedule`: `[730, 1140]`, versione 0. Con questi dati inizializza il gemello.
3. Sul **gemello** (mai sul sistema reale):
   - passo 1 → `[1020, 1140]`: il coordinator controlla, va bene;
   - passo 2 → `[1020, 1100]`: 80 min < 120, **violazione registrata**.
4. Finalize → `CONFLICT` → replan con il motivo. Sul pillbox reale non è stato scritto nulla.

Se invece l'esito fosse `COMPATIBLE`:
- si rilegge `get_schedule`;
- se la versione è ancora 0, si esegue `reschedule_dose(..., base_version=0)` sul reale;
- se nel frattempo è cambiata (per esempio è stata presa una pillola, o è arrivato un altro comando), si fa replan per stato vecchio (`STALE_STATE`).

### Il caso della violazione intermedia

Il piano `[1020, 1100, 1140]` finisce in uno stato sicuro, ma è comunque `CONFLICT`.

Col veicolo sarebbe come pianificare *"destra (corsia occupata) → poi torno al centro"*. Alla fine l'auto è al centro, in una posizione sicura, ma nel mezzo ha invaso una corsia occupata. Il vehicle gate attuale non se ne accorgerebbe, perché giudica ogni passo isolato nel momento in cui arriva. Il coordinator invece **mantiene registrata** la violazione intermedia.

### Collegamento con un limite noto del vehicle

Oggi il Formal Gate *non legge la telemetria dell'ambiente* e si fida di `right_lane_free` dichiarato dal Planner. Il preview supera questo limite su due punti:
- il gemello parte da uno **snapshot letto** dal sistema reale, non da valori dichiarati;
- il **controllo della versione** al commit blocca l'esecuzione se lo stato reale è cambiato tra la simulazione e l'esecuzione.

Per il veicolo sarebbe l'equivalente di rileggere `get_vehicle_telemetry` subito prima di eseguire e annullare se `right_lane_free` è cambiato.

### Dove si colloca nel grafo

```
oggi:     Planner → Formal Gate (AsmetaS, 1 passo) → Environment
preview:  Planner → Formal Gate → Preview Gate (gemello + coordinator + controllo versione) → Environment
                                        └── CONFLICT / UNKNOWN / versione cambiata → Planner
```

---

## 2. Cosa fanno i modelli ASM

### `PreviewCoordinator.asm`

Macchina a fasi `PC_IDLE → PC_ACTIVE → PC_DONE`, pilotata dall'esterno con i comandi `previewBegin`, `previewInspect`, `previewFinalize` e `previewReset`.

- **`r_Begin`**: il preview parte solo se
  - `previewRequestId ≠ 0`,
  - la versione del gemello è uguale a `previewBaseScheduleVersion`,
  - la dose bersaglio è in `[drugIndex, length)`.

  Altrimenti la macchina va subito in `DONE` con esito `UNKNOWN`. Se il preview parte, i gap minimi (`previewMinGap`) vengono copiati in `pcGap`.
- **`r_Inspect`**, una volta per ogni passo già eseguito sul gemello:
  - se il comando **non è stato osservato**, `pcUnknown := true`. Il comando conta come osservato (`pcCommandObserved`) se tutte queste condizioni sono vere:
    - ack corretto: `lastApplied = expectedId`;
    - nessun rifiuto: `lastRejected ≠ expectedId`;
    - indice nel range;
    - versione = `pcLastVersion + 1`;
    - valore scritto = orario atteso;
  - se `not pcScheduleSafe` o il goal opzionale non è rispettato, `pcAllSafe := false`;
  - entrambi i flag sono **latch**: una volta accesi restano accesi fino alla fine. Per questo una violazione intermedia resta registrata.
- **`r_Finish`**:
  - `UNKNOWN` se `pcStepsChecked = 0` o `pcUnknown`;
  - altrimenti `COMPATIBLE` se `pcAllSafe ∧ pcGoalSatisfied ∧ pcScheduleSafe` (gli ultimi due valutati sullo stato finale);
  - altrimenti `CONFLICT`.
- **`pcPairSafe(t, u, c, d)`** è direzionale:
  - se `t < u` vale `u ≥ t + gap(c,d)`;
  - se `t > u` vale `t ≥ u + gap(d,c)`;
  - se `t = u` è **sempre non sicuro**, anche tra compartimenti diversi.

  `pcScheduleSafe` richiede la condizione per ogni coppia di dosi distinte, su tutti i compartimenti.
- **Goal opzionale** (`previewCheckGoal`): la dose indicata deve essere ≤ `previewGoalLatestTime`. È un input di ogni passo: negli script vale solo al primo inspect.

### `pillboxPreview.asm`, ramo agente

Un comando dell'agente per il compartimento `c`:

| Condizione | Effetto |
| :--- | :--- |
| `commandId = 0` oppure già visto (`= lastApplied` o `= lastRejected`) | nessuno (idempotenza) |
| ID nuovo **e** `baseVersion = scheduleVersion` **e** dose in `[drugIndex, length)` **e** `newTime ≥ systemTime mod 1440` | `replaceAt(time_consumption, dose, newTime)`, `lastApplied := id`, `scheduleVersion + 1` |
| ID nuovo ma almeno un'altra condizione falsa | `lastRejected := id`, versione invariata |

`r_AdvanceScheduleVersion` è l'unico punto che scrive la versione: al massimo un incremento per passo.

### Commit sul sistema live (`scheduler.asm`, `r_ResolveAgentPreview`)

Si committa solo se tutte queste condizioni sono vere:
- la versione live è uguale a quella di partenza;
- il preview è completato;
- l'ID del risultato è quello della richiesta;
- `previewResultBaseVersion` è quella di partenza;
- l'esito è `PREVIEW_COMPATIBLE`.

Altrimenti c'è `REPLAN`, con motivo `STALE_STATE`, `PREVIEW_CONFLICT_REASON` oppure `PREVIEW_UNAVAILABLE`.

---

## 3. Design proposto

Pillbox, compartimenti e dosi sono dominio, quindi vanno in `use_cases/`. In `core/` va solo il contratto generico.

```
core/preview/
  types.py           PreviewOutcome (COMPATIBLE/CONFLICT/UNKNOWN), PreviewResult,
                     Protocol PreviewSystem[Snap, Cmd, Obs], Protocol PreviewChecker
  runner.py          run_preview(system, checker, request, plan) -> PreviewResult
                     (begin → per passo: system.apply + checker.inspect → finalize)
  commit_guard.py    decide_commit(result, pending_version, live_version) -> COMMIT | REPLAN(reason)

use_cases/pillbox/
  model.py                 Snapshot, AgentCommand, PreviewObservation, PlanStep, PreviewRequest
  preview_coordinator.py   traduzione di PreviewCoordinator.asm
  twin_in_memory.py        InMemoryPillboxPreview(PreviewSystem): ramo agente di pillboxPreview.asm

tests/use_cases/pillbox/
  test_preview_coordinator.py
```

### Interfaccia `PreviewSystem`

È asincrona, perché il client di AsmetaS@run.time userà HTTP. Ricalca il ciclo di vita di una sessione ASM, così il gemello in memoria **resta sostituibile** con un client di AsmetaS@run.time che gira `pillboxPreview.asm`:

```python
class PreviewSystem(Protocol[Snap, Cmd, Obs]):
    async def reset(self, snapshot: Snap) -> Obs      # init del gemello dallo snapshot live
    async def apply(self, command: Cmd) -> Obs        # = un passo ASM con i monitored del comando
    async def observe(self) -> Obs                    # = lettura degli out del gemello
    async def close(self) -> None
```

`PreviewObservation` contiene esattamente i `monitored` che il coordinator legge dal gemello: `time_consumption`, `drug_index`, `schedule_version`, `last_applied`, `last_rejected` per compartimento. Il coordinator è sincrono e puro e viene pilotato dal runner, come fa lo script `.asmsh`.

### Integrazione con MCP e LangGraph (fase successiva)

- **`UseCaseConfig`**: campo opzionale `preview: PreviewConfig | None` con la factory del checker e del gemello e il nome del tool di commit. `core/` resta senza conoscenza del dominio.
- **Nodo `preview_gate`** tra Formal Gate ed Environment. Esegue in ordine: snapshot con `get_schedule`, `run_preview`, rilettura della versione live, `decide_commit`. Se c'è COMMIT inoltra all'Environment, se c'è REPLAN torna al Planner con il motivo.
- **Server MCP** `use_cases/pillbox/pillbox_mcp_server.py`: `get_schedule` (`readOnlyHint`) e `reschedule_dose` con la stessa idempotenza del modello live.
- **`AgentState`**: nuovi campi `preview_result` e `pending_schedule_version`.

---

## 4. Casi di test

Setup: `compartment1 = [360]` (fosamax), `compartment2 = [730, 1140]` (sumatriptan), `systemTime = 350`, versione 0.
Gap minimi: `(c1,c1) = (c1,c2) = (c2,c1) = 360`, `(c2,c2) = 120`.
Ogni passo del piano è `(compartimento, dose_index, nuovo orario)`.

| Piano su `compartment2` | Schedule dopo ogni passo | Esito | Perché |
| :--- | :--- | :--- | :--- |
| `(0→1020)` | `[1020, 1140]` | `COMPATIBLE` | 1140 − 1020 = 120 ≥ 120 |
| `(0→1020), (1→1100)` | … `[1020, 1100]` | `CONFLICT` | 80 < 120 |
| `(0→1020), (1→1100), (1→1140)` | … `[1020, 1100]` … `[1020, 1140]` | `CONFLICT` | stato finale sicuro, ma la violazione intermedia resta registrata |
| `(0→1020), (1→1160)` | … `[1020, 1160]` | `COMPATIBLE` | 140 ≥ 120 |

Casi `UNKNOWN`:

| Caso | Dove si blocca |
| :--- | :--- |
| Versione dello schedule vecchia | `r_Begin` (versione gemello ≠ `baseScheduleVersion`), oppure il gemello rifiuta il comando |
| Indice dose fuori range | `r_Begin`, oppure rifiuto del gemello → `pcCommandObserved` falso |
| Piano vuoto | `r_Finish` con `pcStepsChecked = 0` |
| Command ID ripetuto | il gemello lo ignora, la versione non avanza → non osservato |
| Orario nel passato (`newTime < systemTime mod 1440`) | rifiuto del gemello (`lastRejected := id`) → non osservato |

---

## 5. Decisioni aperte

1. **Cosa si committa.** `scheduler.asm` committa solo la riparazione candidata (il primo passo); gli altri passi servono come lookahead controfattuale. La proposta è fare lo stesso.
2. **Goal per passo.** Scadenza opzionale per `PlanStep`, più un goal opzionale al finalize.
3. **Collocazione.** `core/preview/` (contratti generici) + `use_cases/pillbox/` (traduzione ASM). Il caso `pillbox` non sarà selezionabile finché non avrà un `config.py`.
4. **Dipendenze di test.** `requirements-dev.txt` con `pytest` e `pytest-asyncio`.
