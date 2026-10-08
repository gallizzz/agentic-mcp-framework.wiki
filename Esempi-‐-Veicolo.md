# Esempi di Esecuzione: Scenario Veicolo

Questa pagina raccoglie i log e le tracce reali di esecuzione dell'agente integrato con il server AsmetaS e il modello di guida autonoma [`SafetyEnforcerModel.asm`](Formal-Verification-con-AsmetaS).

---

## 1. Inizializzazione e Handshake A2A

All'avvio dell'agente, il framework scopre i server, verifica i contratti delle Agent Card, interroga il server AsmetaS e garantisce la presenza del modello runtime:

<img width="1392" height="200" alt="Inizializzazione" src="https://github.com/user-attachments/assets/a33cd650-1dc5-4a7e-b012-4852060813b8" />

---

## 2. Scenario 1: Interrogazione Telemetria (Bypass del Gate)

Quando l'utente richiede informazioni sullo stato del sistema, il Planner formula una query di percezione:

<img width="982" height="170" alt="immagine" src="https://github.com/user-attachments/assets/0d641983-228b-458a-a92c-e10c0d1ce9f1" />

* **Spiegazione:** Il Formal Gate riconosce automaticamente che `get_vehicle_telemetry` è una funzione non-attuativa ed emette un **`BYPASS`**, evitando falsi allarmi e restituendo immediatamente lo stato.

---

## 3. Scenario 2: Approvazione, Violazione e Formal Shielding (Safety Enforcer)


<img width="1860" height="700" alt="Interazione con l'agente" src="https://github.com/user-attachments/assets/ff086688-c118-419d-989f-ed13d2910a3c" />

* **Approvazione:** Il Planner estrae il parametro numerico `speed_delta: 10`. AsmetaS valuta la regola ASM: non essendoci la corsia libera, l'azione `FASTER` è autorizzata (**`APPROVED`**). L'attuatore incrementa la velocità esattamente di 10 km/h (da 50 a 60 km/h).

* **Violazione:** Il modello ASM valuta la regola:
  ```asm
  if (rightLaneFree) then outAction := LANE_RIGHT else outAction := inputAction
  ```
  Poiché `rightLaneFree` è vero, l'ASM impone obbligatoriamente `LANE_RIGHT`. Il Formal Gate rileva la violazione rispetto a `FASTER` e applica lo **Shielding formale**, sanificando l'azione ed eseguendo la manovra protetta sull'ambiente.

---

## 4. Scenario 3: Spostamento di Corsia e Semantica della Regola ASM

<img width="1857" height="262" alt="Comportamento inaspettato" src="https://github.com/user-attachments/assets/3cdd5fe5-0145-4ef1-90dc-7e736ecf9225" />

### Perché viene approvato anche se `rightLaneFree` è `False`?
Perché questo specifico modello ASM specifica **unicamente l'obbligo di occupare la corsia di destra se libera** (*"Keep right rule"*), e non include una regola esplicita di prevenzione collisioni (es. *"se la corsia non è libera, vieta di andare a destra"*).

Per vietare lo spostamento a destra quando la corsia è occupata, il modello ASM richiederebbe una guardia aggiuntiva:
```asm
if (not rightLaneFree and inputAction = LANE_RIGHT) then
    outAction := IDLE // oppure STOP
```

---

## 5. Verifica: comunicazione tra agente e WS

<img width="1827" height="500" alt="comunicazione-agente-ws" src="https://github.com/user-attachments/assets/bde5b395-c1a7-4c33-9741-f62485b752df" />

Da questo split si può notare che l'agente esegue effettivamente chiamate ad AsmetaS Web Service.

---
## 7. Pagine Correlate
* [Architettura & Framework](Architettura-&-Framework)
* [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)
* [Federazione A2A e Contratti](Federazione-A2A-e-Contratti)
* [Integrazioni](Integrazioni)