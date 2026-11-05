# Preview-Based Runtime Enforcement

> [!NOTE]
> **Stato: implementato** e unico flusso del progetto (architettura PGA, già in `master`), caso di studio `use_cases/pillbox/`. La ricerca della correzione è deterministica (commit `29d27c8`) e la lentezza su finestre ampie risulta risolta (vedi sezione 4).

Il componente estende il Formal Gate con una verifica **controfattuale**. Quando l'enforcer corregge un'azione dell'agente, la correzione e il resto del piano vengono simulati su un **gemello isolato** del sistema. La correzione viene eseguita sul sistema reale solo se:
- l'esito della simulazione è `COMPATIBLE`;
- lo stato reale non è cambiato nel frattempo.

In tutti gli altri casi l'agente deve ripianificare.

**Principio guida:** tutte le decisioni di safety stanno nei modelli ASM. Python si limita ad avviare le sessioni su AsmetaS-web-service, eseguire i passi, passare gli output di un modello come input di un altro e controllare che richieste, comandi e conferme corrispondano. Non si usa AsmetaComp.

---

## 1. Esiti e Corrispondenza nel Grafo

Il server MCP risponde con una decisione dello scheduler, che il Formal Gate traduce in un verdetto (`DECISION_VERDICTS` in `enforcement/contracts.py`):

| Scheduler | Formal Gate | Cosa succede |
| :--- | :--- | :--- |
| `ALLOW` | `APPROVED` | azione eseguita così com'è; il Planner prosegue |
| `REPLACE` | `SHIELDED` | eseguita la versione corretta (es. 17:30 → 17:00); il Planner prosegue |
| `REPLAN` | `REPLAN` | nulla eseguito; il Planner riceve il motivo e ripianifica |
| `BLOCK` | `BLOCKED` | nulla eseguito; il Planner può solo spiegare all'utente, senza tool |

Ruoli dei componenti:

| Ruolo | Componente |
| :--- | :--- |
| Server MCP | `use_cases/pillbox/mcp_server.py` (contiene il framework di enforcement) |
| Tool attuativo | `submit_plan` (unico ammesso) |
| Tool di sola lettura (`readOnlyHint`) | `get_system_state`, `get_plan_status` |
| Chi decide | `scheduler.asm` + `PreviewCoordinator.asm` |
| Stato su cui si ragiona | **letto** dal pillbox simulato (`pillboxDevice.asm`), non dichiarato dal Planner |
| Cosa viene verificato | la prima azione e, se va corretta, anche il resto del piano sul gemello |
| Chi esegue | il server MCP stesso, con conferma (ACK) del pillbox |
| Errore del verificatore | fine turno (`ERROR`), nessuna azione di ripiego |

### Un esempio

Utente: *"sposta il sumatriptan delle 12:10 alle 17:30, poi la seconda dose alle 18:20"*:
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
| `use_cases/pillbox/` | `binding.py` (traduzione da/verso gli I/O ASM), `enforcement.json`, `mcp_server.py`, `run_scenario.py`, `config.py`, `scenarios/` |

### Moduli di `enforcement/`

| Modulo | Ruolo |
| :--- | :--- |
| `rest_client.py` | client REST multi-sessione; chiude solo le proprie sessioni; nessun retry delle scritture |
| `asm_runtime.py` | ciclo di vita delle sessioni; ricostruzione del gemello rigiocando la storia degli input del live, con controllo che lo stato coincida |
| `preview_orchestrator.py` | esegue correzione + azioni residue sul gemello e chiama il coordinatore dopo ogni passo |
| `gateway.py` | richiesta → scheduler → preview → commit sul live → ACK |
| `deploy.py` | carica sul web service i modelli elencati in `enforcement.json` |
| `mcp_facade.py` | tool MCP `get_system_state`, `get_plan_status` (sola lettura) e `submit_plan` |
| `bootstrap.py` | entry point generici `run_mcp_server` e `run_scenario_cli` |
| `contracts.py` | tipi condivisi, protocollo `ModelBinding`, contratto con il Formal Gate |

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

## 4. Limiti noti e questioni aperte

- **Tempo della correzione (risolto):** con la ricerca non deterministica (`choose`) il passo di `scheduler.asm` su finestre ampie (`[0, 1439]`: fosamax e seconda dose del sumatriptan) richiedeva da 2,6 a 218 s e con il timeout di 30 s per chiamata di solito finiva in `recovery_required`. Il commit `29d27c8` lo ha sostituito con una scansione deterministica in un solo passo (`r_FindClosestCorrection`): la richiesta *"sposta il fosamax alle 8"* ora si completa in circa 1 s, con lo stesso esito (`REPLACE` a 370). Il tempo del solo passo ASM non è stato misurato con precisione; la scansione è lineare nell'ampiezza della finestra, quindi finestre molto più ampie di un giorno andrebbero riverificate.
- **Gateway bloccato dopo un errore:** dopo `recovery_required` ogni scrittura è rifiutata fino al riavvio del server MCP.
- **Stato azzerato al riavvio:** il pillbox simulato vive nel processo del server MCP; riavviando l'agente si riparte dalla versione 0.
- **Replay completo a ogni preview:** il gemello rigioca tutta la storia del live (limite di 1000 passi). Va bene per gli esperimenti, non per sessioni lunghe.
- **Hash dei sorgenti:** il controllo che i modelli non cambino durante l'esecuzione copre `resources/models/`, non le librerie.
- **Piano spezzato:** che il Planner non spezzi un piano dopo `PREVIEW_CONFLICT_REASON` è garantito solo dalle istruzioni, non dal server.

---
