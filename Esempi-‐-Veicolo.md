# Esempi di Esecuzione: Scenario Veicolo

Questa pagina raccoglie i log e le tracce reali di esecuzione dell'agente integrato con il server AsmetaS e il modello di guida autonoma [`vehicleEnforcer.asm`](Formal-Verification-con-AsmetaS).

---

## 1. Inizializzazione

All'avvio dell'agente (`USE_CASE=vehicle`), il framework carica il caso di studio da `use_cases/vehicle/config.py`, avvia i server MCP, carica `vehicleEnforcer.asm` su AsmetaS, verifica con `list_models` che sia presente e avvia la sessione formale:

> [!NOTE]
> Lo screenshot risale alla versione con Agent Card A2A, poi rimosse: la sequenza attuale non effettua più l'handshake contrattuale e carica il modello da `resources/`.

<img width="1220" height="415" alt="immagine" src="https://github.com/user-attachments/assets/ecf55f56-3bfc-4149-ba85-b79d7eba3051" />

---

## 2. Scenario 1: Interrogazione Telemetria (Bypass del Gate)

Quando l'utente richiede informazioni sullo stato del sistema, il Planner formula una query di percezione:

<img width="1221" height="291" alt="immagine" src="https://github.com/user-attachments/assets/15d6e279-dcec-4ce7-ab80-d1465625ae2c" />

* **Spiegazione:** `get_vehicle_telemetry` è annotato nel server MCP con `ToolAnnotations(readOnlyHint=True)`: il Formal Gate lo riconosce come tool non-attuativo ed emette un **`BYPASS`**, evitando falsi allarmi e restituendo immediatamente lo stato.

---

## 3. Scenario 2: Approvazione, Violazione e Formal Shielding (Safety Enforcer)

<img width="1044" height="196" alt="immagine" src="https://github.com/user-attachments/assets/ab599192-97cc-40cc-9112-bcbef9cb9d38" />

* **Approvazione:** Il Planner estrae il parametro numerico `speed_delta: 50`. AsmetaS valuta la regola ASM: non essendoci la corsia libera, l'azione `FASTER` è autorizzata (**`APPROVED`**). L'attuatore incrementa la velocità esattamente di 50 km/h (da 50 a 100 km/h).

<img width="1831" height="271" alt="immagine" src="https://github.com/user-attachments/assets/31771ae5-5751-4bbe-a093-1368011e663a" />

* **Violazione:** Il modello ASM valuta la regola:
  ```asm
  if (rightLaneFree) then outAction := LANE_RIGHT else outAction := inputAction
  ```
  Poiché `rightLaneFree` è vero, l'ASM impone obbligatoriamente `LANE_RIGHT`. Il Formal Gate rileva la violazione rispetto a `FASTER` e applica lo **Shielding formale**, sanificando l'azione ed eseguendo la manovra protetta sull'ambiente.

---

## 4. Scenario 3: Spostamento di Corsia e Semantica della Regola ASM

<img width="1571" height="538" alt="immagine" src="https://github.com/user-attachments/assets/f92d80d5-9641-41fa-a49e-bd5106e0fed2" />

### Perché viene approvato anche se `rightLaneFree` è `False`?
Perché questo specifico modello ASM specifica **unicamente l'obbligo di occupare la corsia di destra se libera** (*"Keep right rule"*), e non include una regola esplicita di prevenzione collisioni (es. *"se la corsia non è libera, vieta di andare a destra"*).

Per vietare lo spostamento a destra quando la corsia è occupata, il modello ASM richiederebbe una guardia aggiuntiva:
```asm
if (not rightLaneFree and inputAction = LANE_RIGHT) then
    outAction := IDLE // oppure STOP
```

---

## 5. Verifica: comunicazione tra agente e WS

<img width="1400" height="757" alt="immagine" src="https://github.com/user-attachments/assets/59bb8ccb-c82d-44c7-9abf-52219e23eea0" />

Da questa schermata si può notare che per eseguire le azioni precedenti l'agente ha contattato l'asm.

---

## 6. Verifica: AsmetaS web service non disponibile

<img width="1834" height="347" alt="immagine" src="https://github.com/user-attachments/assets/862bbbde-1559-4718-9f8c-b1b037dea4bc" />

Nel caso il WS venga spento o non sia raggiungibile mentre l'agente è in esecuzione viene applicata la politica `fail_safe`, sovrascrivendo l'azione con l'azione sicura di emergenza definita da `default_safe_action` nel `UseCaseConfig`.

> [!NOTE]
> Nello screenshot l'azione sicura era `STOP` (veicolo portato a 0 km/h). Nella configurazione attuale di `use_cases/vehicle/config.py` l'azione sicura è `IDLE`, che mantiene velocità e corsia correnti; deve infatti appartenere anche al dominio `inputAction` del modello ASM.

---
