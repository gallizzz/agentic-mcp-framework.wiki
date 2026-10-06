# Formal Verification con AsmetaS

Questa pagina illustra i fondamenti teorici e l'implementazione pratica del guardiano formale basato su **AsmetaS** e **Abstract State Machines (ASM)** all'interno di **agentic-mcp-framework**.

---

## 1. Fondamenti Teorici: Abstract State Machines (ASM)

Le **Abstract State Machines (ASM)**, introdotte da Yuri Gurevich, forniscono un modello matematico rigoroso per descrivere sistemi discreti a transizioni di stato. 

Uno stato di un'ASM è una struttura algebrica che associa a un insieme di simboli di funzione i rispettivi valori in specifici domini.

### Tipi di Funzioni in un'ASM
1. **`monitored` (Monitorate / Ingressi)**:
   - Valori letti dall'ambiente esterno ad ogni passo di esecuzione.
   - Nell'architettura agentica, rappresentano sia le letture dei sensori (es. `rightLaneFree: Boolean`) sia l'intenzione candidata formulata dall'LLM (es. `inputAction: Actions`).
   - L'ASM non può modificare queste funzioni: le assume come stimoli esterni.
2. **`controlled` (Controllate)**:
   - Variabili di stato interne gestite e modificate dalle regole di transizione dell'ASM.
3. **`out` (Uscite)**:
   - Decisioni prodotte dall'ASM verso il mondo esterno (es. `outAction: Actions`). Rappresentano l'azione sicura validata o corretta dalla logica formale.
4. **`static`**:
   - Costanti immutabili del modello matematico.

---

## 2. Il Microservizio `AsmetaS@run.time`

Il simulatore formale opera come microservizio REST (`AsmetaS-web-service`), esponendo il motore di esecuzione `AsmetaServer.jar` su `http://localhost:8080`:

* **`POST /upload-model` & `POST /upload-library`**: Carica in memoria i modelli `.asm` e le librerie (es. `StandardLibrary.asm`).
* **`GET /model-list`**: Elenca i modelli pronti per l'esecuzione.
* **`POST /start?name={model}`**: Inizializza un'istanza di simulazione (`SimulationContainer`) restituendo un ID numerico di sessione positivo.
* **`PUT /step`**: Esegue uno step di transizione formale inviando le variabili monitorate ed estraendo le uscite calcolate.
* **`DELETE /stop-model?id={id}`**: Termina la sessione liberando lo slot nel container.

> [!NOTE]
> Il container Java di AsmetaS ha un limite strutturale di **10 simulazioni concorrenti**. Se si supera tale capacità, il server restituisce ID negativi (es. `-4: FullMapException`). Il server MCP [`mcp_server/asmetas/asmetas_mcp_server.py`] implementa un meccanismo che intercetta gli ID non validi, pulisce le sessioni orfane e ristabilisce la connessione in modo trasparente.

---

## 3. Analisi della Specifica Formale: `SafetyEnforcerModel.asm`

Il modello di riferimento utilizzato per lo scenario del veicolo è definito in [`AsmetaS-web-service/resources/models/SafetyEnforcerModel.asm`](https://github.com/foselab/AsmetaS-web-service/blob/main/resources/models/SafetyEnforcerModel.asm):

### Valutazione Matematica degli Scenari:

#### Scenario A: Richiesta di accelerazione con corsia libera
* **Ingressi**: `inputAction = FASTER`, `rightLaneFree = true`.
* **Valutazione della regola**:
  - La guardia `if (rightLaneFree)` è vera.
  - L'ASM assegna: `outAction := LANE_RIGHT`.
* **Esito Gate**:
  - L'azione richiesta dall'LLM (`FASTER`) differisce dall'azione imposta dall'ASM (`LANE_RIGHT`).
  - Il Gate emette **`VIOLATION`** e attiva lo **Shielding**, inviando `LANE_RIGHT` all'attuatore.

#### Scenario B: Richiesta di accelerazione con corsia occupata
* **Ingressi**: `inputAction = FASTER`, `rightLaneFree = false`.
* **Valutazione della regola**:
  - La guardia `if (rightLaneFree)` è falsa.
  - Viene eseguito il ramo `else`: `outAction := inputAction = FASTER`.
* **Esito Gate**:
  - $\text{inputAction} == \text{outAction} == \text{FASTER}$.
  - Il Gate emette **`APPROVED`** e l'accelerazione viene eseguita inalterata.

#### Scenario C: Spostamento volontario a destra con corsia occupata
* **Ingressi**: `inputAction = LANE_RIGHT`, `rightLaneFree = false`.
* **Valutazione della regola**:
  - La guardia è falsa $\rightarrow$ ramo `else`: `outAction := inputAction = LANE_RIGHT`.
* **Esito Gate**:
  - Il Gate rileva che l'azione richiesta coincide con l'azione prodotta e conferma **`APPROVED`**.

> [!IMPORTANT]
> **Perché lo spostamento a destra è approvato anche con corsia non libera?**
> Perché la regola del modello modella **esclusivamente** l'obbligo del Codice della Strada di impegnare la corsia più libera a destra (*"Keep right rule"*). Non modella la prevenzione delle collisioni. 
> Per impedire cambi corsia quando la corsia è occupata, la specifica formale dovrebbe includere una regola di sicurezza supplementare:
> ```asm
> if (not rightLaneFree and inputAction = LANE_RIGHT) then
>     outAction := IDLE // oppure STOP
> ```

---

## 4. Agnosticità del `FormalGateNode`

Il nodo [`agent/formal_gate_node.py`] è stato ingegnerizzato per essere **completamente agnostico rispetto all'ambiente**:
1. **Nessun accoppiamento al filesystem**: nessuna lettura di file di stato locali su `/tmp`.
2. **Nessuna regex linguistica specifica**: nessuna parola chiave sul veicolo (es. `corsia destra libera`). La comprensione semantica è delegata interamente all'LLM (Planner).
3. **Normalizzazione Automatica**: converte dinamicamente le chiavi da `snake_case` (convenzione Python per i tool arguments) a `camelCase` (convenzione standard dei modelli AsmetaS):
   $$\text{right\_lane\_free} \longrightarrow \text{rightLaneFree}$$
   $$\text{battery\_critical} \longrightarrow \text{batteryCritical}$$
4. **Bypass dei Tool di Lettura**: riconosce pattern di interrogazione e telemetria, evitando di bloccare query di percezione innocue.

---

## 5. Pagine Correlate
* [Architettura & Framework](Architettura-&-Framework)
* [Federazione A2A e Contratti](Federazione-A2A-e-Contratti)
* [Integrazioni](Integrazioni)
* [Esempi - Veicolo](Esempi-‐-Veicolo)
