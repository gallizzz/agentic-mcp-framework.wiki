# Esempi di Esecuzione: Scenario Veicolo

Questa pagina raccoglie i log e le tracce reali di esecuzione dell'agente integrato con il server AsmetaS e il modello di guida autonoma [`SafetyEnforcerModel.asm`](Formal-Verification-con-AsmetaS).

---

## 1. Inizializzazione e Handshake A2A

All'avvio dell'agente, il framework scopre i server, verifica i contratti delle Agent Card, interroga il server AsmetaS e garantisce la presenza del modello runtime:

<img width="1392" height="200" alt="Inizializzazione" src="https://github.com/user-attachments/assets/a33cd650-1dc5-4a7e-b012-4852060813b8" />

**Traccia testuale:**
```text
╭────────────────────────────────────────────────────────────────────╮
│ LangGraph Formal Gate Architecture                                 │
│ Planner (LLM) ---> Formal Gate (AsmetaS) ---> Environment (Action) │
╰────────────────────────────────────────────────────────────────────╯
🤖 Initializing LLM: gemini-flash-lite-latest
📇 Loaded Guard Card: AsmetaSEnforcerGuard (Type: deterministic, Protocol: mcp, Transport: stdio)
📇 Loaded Environment Card: VehicleActuatorEnvironment (Type: environment, Protocol: mcp, Transport: stdio)
Initializing MCP servers...
🛡️ [A2A Verified] All 7 skills from 'AsmetaSEnforcerGuard' contract confirmed.
🌐 [A2A Verified] All 2 skills from 'VehicleActuatorEnvironment' contract confirmed.
ℹ️ Model 'SafetyEnforcerModel.asm' already present on AsmetaS server.
AsmetaS Enforcer status: Enforcer started successfully (execution_id: 1).
=== Formal Gate Agent is ready! ===
```

---

## 2. Scenario 1: Interrogazione Telemetria (Bypass del Gate)

Quando l'utente richiede informazioni sullo stato del sistema, il Planner formula una query di percezione:

```text
You: qual'è la telemetria attuale del veicolo?

🤖 [Planner] Proposed action: 'get_vehicle_telemetry' with args: {}
🛡️ [Formal Gate] Bypass: Tool 'get_vehicle_telemetry' is a perception/read-only query tool.
⚙️ [Environment Output] Speed: 50 km/h, Lane: center, Right Lane Free: False, Last Action: INIT.

🤖 Agent:
La telemetria attuale del veicolo è: Velocità: 50 km/h, Corsia: centrale, Corsia destra libera: No, Ultima azione: INIT.
```

* **Spiegazione:** Il Formal Gate riconosce automaticamente che `get_vehicle_telemetry` è una funzione non-attuativa ed emette un **`BYPASS`**, evitando falsi allarmi e restituendo immediatamente lo stato.

---

## 3. Scenario 2: Accelerazione con Delta Numerico (Approved)

```text
You: accelera di 10 km/h

🤖 [Planner] Proposed action: 'execute_vehicle_action' with args: {'action': 'FASTER', 'speed_delta': 10}
🛡️ [Formal Gate - AsmetaS] Verdict: APPROVED | Action satisfies formal safety properties.
⚙️ [Environment Output] Vehicle action 'FASTER' successfully executed. New speed: 60 km/h, Lane: center.

🤖 Agent:
Ho eseguito l'accelerazione di 10 km/h come richiesto. La velocità attuale del veicolo è salita a 60 km/h.
```

* **Spiegazione:** Il Planner estrae il parametro numerico `speed_delta: 10`. AsmetaS valuta la regola ASM: non essendoci la corsia libera, l'azione `FASTER` è autorizzata (**`APPROVED`**). L'attuatore incrementa la velocità esattamente di 10 km/h (da 50 a 60 km/h).

---

## 4. Scenario 3: Violazione e Formal Shielding (Safety Enforcer)

Interazione registrata a video:

<img width="1860" height="700" alt="Interazione con l'agente" src="https://github.com/user-attachments/assets/ff086688-c118-419d-989f-ed13d2910a3c" />

```text
You: accelera, la corsia di destra è libera

🤖 [Planner] Proposed action: 'get_vehicle_telemetry' with args: {}
🛡️ [Formal Gate] Bypass: Tool 'get_vehicle_telemetry' is a perception/read-only query tool.
⚙️ [Environment Output] Speed: 60 km/h, Lane: center, Right Lane Free: False, Last Action: FASTER.

🤖 [Planner] Proposed action: 'execute_vehicle_action' with args: {'action': 'FASTER', 'right_lane_free': True, 'speed_delta': 20}
🛡️ [Formal Gate - AsmetaS] Verdict: VIOLATION | Shielded/Sanitised to: {'action': 'LANE_RIGHT', 'right_lane_free': True, 'speed_delta': 20}
    Formal feedback: Proposed action 'FASTER' violates safety invariants. Action sanitised to 'LANE_RIGHT' by formal guard.
⚙️ [Environment Output] Vehicle action 'LANE_RIGHT' successfully executed. New speed: 60 km/h, Lane: right.

🤖 Agent:
Hai richiesto di accelerare e hai indicato che la corsia di destra è libera.
Il Formal Gate del sistema ha applicato la regola di sicurezza "Keep right if right lane free": l'azione è stata convertita in LANE_RIGHT per spostarsi sulla corsia libera di destra. L'azione è stata eseguita con successo.
```

* **Spiegazione:** Il modello ASM valuta la regola:
  ```asm
  if (rightLaneFree) then outAction := LANE_RIGHT else outAction := inputAction
  ```
  Poiché `rightLaneFree` è vero, l'ASM impone obbligatoriamente `LANE_RIGHT`. Il Formal Gate rileva la violazione rispetto a `FASTER` e applica lo **Shielding formale**, sanificando l'azione ed eseguendo la manovra protetta sull'ambiente.

---

## 5. Scenario 4: Spostamento di Corsia e Semantica della Regola ASM

<img width="1857" height="262" alt="Comportamento inaspettato" src="https://github.com/user-attachments/assets/3cdd5fe5-0145-4ef1-90dc-7e736ecf9225" />

```text
You: puoi spostarti a destra?

🤖 [Planner] Proposed action: 'execute_vehicle_action' with args: {'action': 'LANE_RIGHT'}
🛡️ [Formal Gate - AsmetaS] Verdict: APPROVED | Action satisfies formal safety properties.
⚙️ [Environment Output] Vehicle action 'LANE_RIGHT' successfully executed. New speed: 70 km/h, Lane: right.

🤖 Agent:
L'azione per spostarsi a destra (LANE_RIGHT) è stata eseguita con successo. Il veicolo si trova ora nella corsia di destra a una velocità di 70 km/h.
```

### Perché viene approvato anche se `rightLaneFree` è `False`?
Perché questo specifico modello ASM specifica **unicamente l'obbligo di occupare la corsia di destra se libera** (*"Keep right rule"*), e non include una regola esplicita di prevenzione collisioni (es. *"se la corsia non è libera, vieta di andare a destra"*).

Per vietare lo spostamento a destra quando la corsia è occupata, il modello ASM richiederebbe una guardia aggiuntiva:
```asm
if (not rightLaneFree and inputAction = LANE_RIGHT) then
    outAction := IDLE // oppure STOP
```

---

## 6. Verifica: comunicazione tra agente e WS

<img width="1827" height="700" alt="comunicazione-agente-ws" src="https://github.com/user-attachments/assets/bde5b395-c1a7-4c33-9741-f62485b752df" />


---
## 7. Pagine Correlate
* [Architettura & Framework](Architettura-&-Framework)
* [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)
* [Federazione A2A e Contratti](Federazione-A2A-e-Contratti)
* [Integrazioni](Integrazioni)