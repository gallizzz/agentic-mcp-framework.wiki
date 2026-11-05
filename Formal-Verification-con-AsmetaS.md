# Formal Verification con AsmetaS

Questa pagina illustra i fondamenti teorici e l'implementazione pratica del guardiano formale basato su **AsmetaS** e **Abstract State Machines (ASM)** all'interno di **agentic-mcp-framework**.

---

## 1. Fondamenti Teorici: Abstract State Machines (ASM)

Le **Abstract State Machines (ASM)**, introdotte da Yuri Gurevich, forniscono un modello matematico rigoroso per descrivere sistemi discreti a transizioni di stato. 

Uno stato di un'ASM è una struttura algebrica che associa a un insieme di simboli di funzione i rispettivi valori in specifici domini.

### Tipi di Funzioni in un'ASM
1. **`monitored` (Monitorate / Ingressi)**:
   - Valori letti dall'ambiente esterno ad ogni passo di esecuzione.
   - Nell'architettura agentica, rappresentano le letture dello stato del sistema (es. `scheduleVersion: Natural`, `previewOutcome: PreviewOutcome`) e la richiesta dell'agente (es. `agentRequestedTime: Natural`).
   - L'ASM non può modificare queste funzioni: le assume come stimoli esterni.
2. **`controlled` (Controllate)**:
   - Variabili di stato interne gestite e modificate dalle regole di transizione dell'ASM.
3. **`out` (Uscite)**:
   - Decisioni prodotte dall'ASM verso il mondo esterno (es. `agentDecision: AgentDecision`, `agentReason: AgentReason`). Rappresentano la decisione dell'enforcer e, con `REPLACE`, la correzione calcolata dalla logica formale.
4. **`static`**:
   - Costanti immutabili del modello matematico.

---

## 2. Il Microservizio `AsmetaS@run.time`

Il simulatore formale opera come microservizio REST (`AsmetaS-web-service`), che espone il motore di esecuzione `AsmetaServer.jar` su `http://localhost:8080` (variabile `ASMETAS_URL`). Il servizio **non è modificabile**; il framework lo usa solo tramite il client [`enforcement/rest_client.py`], che gestisce più sessioni, chiude soltanto le proprie e non ritenta mai le scritture.

Endpoint utilizzati:

* **`GET /model-list`**: elenca i modelli presenti (inventario, usato dopo il caricamento per verificare che il servizio li conservi).
* **`POST /upload-model`**: carica un modello o una libreria (`enforcement/deploy.py`).
* **`POST /start?name={model}`**: avvia una sessione di simulazione e restituisce un ID numerico positivo.
* **`PUT /step`**: esegue un passo di transizione inviando le variabili monitorate ed estraendo le uscite calcolate.
* **`GET /get-model-status?id={id}`**: legge lo stato corrente di una sessione senza avanzare.
* **`GET /running-models`**: elenca le sessioni attive (decide se il servizio è libero).
* **`DELETE /stop-model?id={id}`**: termina la sessione liberando lo slot.

> [!IMPORTANT]
> Il caricamento dei modelli (`POST /upload-model`) avviene all'avvio del server MCP del caso di studio con `enforcement/deploy.py`, sui file elencati nella sezione `asmeta` di `enforcement.json`. A servizio libero carica tutto sostituendo i file omonimi; con sessioni attive carica solo i file mancanti. Se il servizio non conserva un file dopo il caricamento, l'avvio fallisce con un errore esplicito.

> [!NOTE]
> Il container Java ha un limite strutturale di **10 simulazioni concorrenti**; oltre, restituisce ID negativi (es. `-4: FullMapException`). Il framework usa poche sessioni per volta (live, enforcer, `configurationMgr`, più gemello e coordinatore durante un preview), che chiude subito dopo l'uso. Un errore o un timeout di `PUT /step` non viene ritentato: il gateway passa a `recovery_required` (vedi [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)).

---

## 3. Analisi della Specifica Formale: i Modelli del Pillbox

I modelli stanno in `resources/models/` e vengono caricati all'avvio. Ognuno ha un ruolo preciso (la tabella completa è in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)):

| Modello | Ruolo formale |
| :--- | :--- |
| `scheduler.asm` | **Enforcer**: valida la richiesta, decide `ALLOW` / `REPLACE` / `REPLAN` / `BLOCK` con un motivo, cerca la correzione, chiede il preview e attende l'ACK. |
| `PreviewCoordinator.asm` | Giudica il piano simulato sul gemello: `PREVIEW_COMPATIBLE`, `PREVIEW_CONFLICT` o `PREVIEW_UNKNOWN`. |
| `pillboxDevice.asm` | Il sistema simulato: applica i comandi e li conferma. |
| `configurationMgr.asm`, `knowledge.asm` | Configurazione aggiornata con lo stato live; dati di dominio (farmaci, interferenze). |

### 3.1 Protocollo dell'enforcer

Lo scheduler è una macchina a fasi (`AgentPhase = AP_IDLE | AP_WAIT_PREVIEW | AP_WAIT_COMMIT`) che dialoga con Python attraverso funzioni `monitored` e `out`. Un passo ASM non contiene mai logica di Python: il gateway si limita a passare il valore di una `out` come `monitored` dell'altro modello.

| Direzione | Funzioni principali |
| :--- | :--- |
| Richiesta → scheduler | `agentRequestPending`, `agentRequestId`, `agentTargetCompartment`, `agentTargetDoseIndex`, `agentRequestedTime`, `patientAvailableFrom`, `agentGoalLatestTime`, `agentExpectedScheduleVersion` |
| Stato live → scheduler | `scheduleVersion`, `lastAppliedCommandId`, `lastRejectedCommandId`, finestra clinica (`clinicalEarliestTime`, `clinicalLatestTime`) |
| Scheduler → Python | `agentDecision`, `agentReason`, `decisionRequestId`, richiesta di preview (`previewRequested`, `previewCandidateTime`, ...), comando (`commandId`, `newTime`, `agentUpdate`) |
| Coordinatore → scheduler | `previewCompleted`, `previewOutcome`, `previewResultRequestId`, `previewResultBaseVersion` |

Motivi restituiti (`AgentReason`): `NO_REASON`, `INVALID_TARGET`, `STALE_STATE`, `INVALID_WINDOW`, `NO_LOCAL_REPAIR`, `PREVIEW_CONFLICT_REASON`, `PREVIEW_UNAVAILABLE`, `REACTIVE_PRIORITY`, `COMMIT_REJECTED`, `COMMIT_TIMEOUT`.

### 3.2 Ricerca deterministica della correzione

Quando l'orario richiesto non è ammissibile, lo scheduler cerca l'orario ammissibile più vicino con la regola `r_FindClosestCorrection`:

```asm
rule r_FindClosestCorrection =
    seq
        par
            repairScanTime := clinicalEarliestTime
            repairBestTime := 0n
            repairBestDistance := 0
            repairFound := false
        endpar
        while repairScanTime <= clinicalLatestTime do
            seq
                if agentTimeAdmissible(repairScanTime) then
                    let ($distance = agentTimeDistance(repairScanTime,agentRequestedTime)) in
                        if not repairFound or $distance < repairBestDistance then
                            par
                                repairBestTime := repairScanTime
                                repairBestDistance := $distance
                                repairFound := true
                            endpar
                        endif
                    endlet
                endif
                repairScanTime := repairScanTime + 1n
            endseq
    endseq
```

* **Una sola scansione crescente** della finestra clinica: a parità di distanza resta l'orario più basso, quindi il risultato è deterministico.
* **Tutte le iterazioni avvengono nello stesso passo ASM** (`seq` / `while`), senza stati intermedi visibili all'esterno.
* Se `repairFound` resta falso, la decisione è `REPLAN` con motivo `NO_LOCAL_REPAIR`; altrimenti lo scheduler chiede il preview della correzione.
* Dal commit `29d27c8` sostituisce un `choose` con condizione di minimalità (`forall` annidato), che AsmetaS valutava provando gli orari in ordine casuale con tempi molto variabili (vedi la sezione sui limiti in [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)).

### 3.3 Esempio: dose del sumatriptan

Dato `compartment2 = [730, 1140]`, gap minimo 120 tra due dosi e richiesta *dose 0 → 1050*:
* 1050 dista 90 minuti da 1140: non è ammissibile;
* l'orario ammissibile più vicino alla richiesta è 1020 (120 minuti da 1140), quindi `REPLACE`;
* sul gemello si simula la correzione e il coordinatore risponde `PREVIEW_COMPATIBLE`; solo allora il comando va al sistema live.

Con una seconda azione `dose 1 → 1100` il gemello arriva a `[1020, 1100]` (80 < 120): `PREVIEW_CONFLICT` e quindi `REPLAN` con `PREVIEW_CONFLICT_REASON`, senza scrivere nulla sul sistema reale. Le tracce complete sono in [Esempi](Esempi).

---

## 4. Agnosticità del Framework

`core/` ed `enforcement/` sono indipendenti dal dominio: nessuna regola di safety è scritta in Python e ogni verdetto viene dagli ASM (vedi [Architettura](Architettura) e [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)). Per un nuovo dominio servono un modello del sistema, un enforcer e un coordinatore del preview, con le interfacce lette dal binding (vedi [Nuovo Caso di Studio](Nuovo-Caso-di-Studio)).
