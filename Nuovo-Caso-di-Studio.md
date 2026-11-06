# Nuovo Caso di Studio

Guida per sostituire il portapillole con un altro sistema critico senza toccare `core/` né `enforcement/`. Il server MCP e i suoi tool sono descritti in [Integrazione MCP](Integrazione-MCP).

---

### Struttura di un caso di studio

```text
use_cases/
└── pillbox/
    ├── config.py          # UseCaseConfig (comando del server, passi per turno, istruzioni al Planner)
    ├── mcp_server.py      # Chiama enforcement.bootstrap.run_mcp_server(binding, enforcement.json)
    ├── binding.py         # ModelBinding: traduzione da/verso gli I/O degli ASM
    ├── enforcement.json   # Modelli da caricare e parametri fidati
    ├── run_scenario.py    # Esperimenti senza LLM (facoltativo)
    └── scenarios/         # Piani JSON (M1, M2-A, M2-B, M2-C)
```

L'architettura pluggable permette di sostituire il portapillole con un altro sistema critico senza toccare `core/` ed `enforcement/`:

```mermaid
flowchart TD
    Step1["1. Modelli ASM<br/>(resources/models/)"] --> Step2["2. enforcement.json<br/>(use_cases/&lt;nome&gt;/)"]
    Step2 --> Step3["3. ModelBinding<br/>(use_cases/&lt;nome&gt;/binding.py)"]
    Step3 --> Step4["4. mcp_server.py e config.py"]
    Step4 --> Step5["5. USE_CASE=&lt;nome&gt;<br/>(.env)"]
```

### Passo 1: Aggiungere i Modelli Formali ASM
Metti i modelli in `resources/models/` (le librerie in `resources/libraries/`). Servono un modello per il sistema gestito, uno per l'enforcer e uno per il coordinatore del preview, più eventuali modelli di supporto. Devono importare la libreria con `import StandardLibrary`. Se due modelli condividono dati di dominio, mettili in un modulo importato (come `knowledge.asm` per il pillbox). Evita nomi già presenti in AsmetaS-web-service: `pillbox.asm` è stato rinominato `pillboxDevice.asm` per questo motivo.

### Passo 2: Scrivere `enforcement.json`
La sezione `asmeta` elenca cartelle e file da caricare (percorsi relativi al file); il resto contiene i parametri fidati del dominio:

```json
{
  "asmeta": {
    "models_path": "../../resources/models",
    "libraries_path": "../../resources/libraries",
    "models": ["scheduler.asm", "PreviewCoordinator.asm", "pillboxDevice.asm", "configurationMgr.asm", "knowledge.asm"],
    "libraries": ["StandardLibrary.asm"]
  },
  "system_time": 350,
  "compartments": ["compartment1", "compartment2"],
  "windows": { "compartment1": [[0, 1439]], "compartment2": [[960, 1080], [0, 1439]] },
  "preview_min_gap": { "compartment1": { "compartment1": 360, "compartment2": 360 },
                       "compartment2": { "compartment1": 360, "compartment2": 120 } }
}
```

### Passo 3: Implementare il `ModelBinding`
`use_cases/<nome>/binding.py` implementa il protocollo `ModelBinding` di `enforcement/contracts.py`: **traduce** i dati applicativi da e verso gli I/O degli ASM, senza decidere la sicurezza. Espone i nomi dei modelli (`device_model`, `enforcer_model`, `coordinator_model`, `setup_models`) e i metodi per:
* validare il piano (`validate_plan`), leggere versione e riepilogo dello stato (`version`, `summary`);
* **descrivere il dominio al Planner** (`plan_description`, `reason_glossary`), vedi sotto;
* costruire gli input dell'enforcer, del comando e del preview (`enforcer_inputs`, `command_inputs`, `action_inputs`, `preview_inputs`);
* leggere le uscite (`enforcer_output`, `preview_output`) e riconoscere l'esito del commit (`commit_applied`, `commit_rejected`, `same_target`).

Nessun nome di modello, farmaco, intervallo o scomparto appartiene al core: tutto ciò che è di dominio vive nel binding, in `enforcement.json` e negli ASM.

#### Cosa il binding dice al Planner
Il Planner scopre il sistema solo dai tool MCP. Il framework non ha un prompt per il dominio: compone le descrizioni dai pezzi che il binding fornisce, e il protocollo li rende **obbligatori**, così chi crea un caso di studio sa cosa deve scrivere.

| Metodo del binding | Cosa restituisce | Dove arriva al Planner |
| :--- | :--- | :--- |
| `plan_description()` | Le azioni ammesse (`kind` e `parameters`), le unità di misura e il significato di `goals`, con un esempio. | Si aggiunge alla descrizione del tool `submit_plan`. I campi comuni del piano (`request_id`, `expected_version`, `actions`) li descrive già il framework. |
| `reason_glossary()` | Un dizionario codice → spiegazione, per ogni motivo che l'enforcer può restituire. La voce può dire anche cosa fare dopo (es. rileggere lo stato). | Il gateway aggiunge al risultato di ogni decisione il campo `reason_explanation`, preso dalla voce del motivo restituito. Se il codice non è nel glossario, il campo manca. |
| `summary(state)` | Il riepilogo dello stato: versione, e le informazioni che il Planner deve conoscere (nomi, orari, ultimi comandi). | È il risultato di `get_system_state`. |

`summary` è il posto giusto per le **corrispondenze di dominio** che il Planner deve conoscere (per il pillbox: quale farmaco è in quale scomparto, campo `medication`). Leggile dallo stato degli ASM, così non si duplicano e non si disallineano dal modello.

### Passo 4: `mcp_server.py` e `config.py`

```python
# use_cases/<nome>/mcp_server.py
from pathlib import Path
import sys
sys.path.insert(0, str(Path(__file__).resolve().parents[2]))

from enforcement.bootstrap import run_mcp_server
from use_cases.<nome>.binding import MioBinding

if __name__ == "__main__":
    raise SystemExit(run_mcp_server(MioBinding, Path(__file__).with_name("enforcement.json")))
```

```python
# use_cases/<nome>/config.py
from pathlib import Path
import sys
from core.config import UseCaseConfig

USE_CASE_DIR = Path(__file__).resolve().parent

USE_CASE = UseCaseConfig(
    mcp_server_command=[sys.executable, str(USE_CASE_DIR / "mcp_server.py")],
    max_steps_per_turn=6,
    # istruzioni di dominio per il Planner, in un file Markdown accanto a config.py
    planner_hints=(USE_CASE_DIR / "planner_hints.md").read_text(encoding="utf-8"),
)
```

#### Cosa va nel prompt e cosa no
Un prompt lungo è un segnale che il dominio non è stato descritto dove nasce. Prima di scrivere in `planner_hints` controlla se l'informazione ha un posto migliore:

| Informazione | Dove va |
| :--- | :--- |
| Forma di `submit_plan`, azioni ammesse, parametri, unità, significato di `goals` | `plan_description()` del binding |
| Significato dei motivi dell'enforcer e cosa fare dopo ciascuno | `reason_glossary()` del binding |
| Corrispondenze tra i nomi dell'utente e gli identificativi del sistema (es. farmaco → scomparto) | `summary()` del binding, lette dallo stato degli ASM |
| Regole di comportamento valide per ogni dominio (leggi lo stato prima di agire, non inventare limiti, spiega i motivi usando solo `reason_explanation`) | già nel prompt di base, `core/planner_prompt.md` |
| Parametri numerici del dominio (finestre, gap minimi) | `enforcement.json` e ASM: il Planner non li conosce e **non deve** inventarli |
| Il resto: cosa rappresenta il sistema, come parlare all'utente, conversioni di formato | `planner_hints` |

Per il pillbox `planner_hints` si riduce a quattro punti: cosa rappresenta il sistema, come parlare all'utente (farmaci e orari HH:MM), la conversione dei minuti e la regola di copiare gli orari da `schedule_hhmm`.

**Lingua:** prompt, descrizioni dei tool, `planner_hints`, `plan_description()` e glossario sono scritti in **inglese**. Il prompt di base dice al Planner di rispondere nella lingua dell'utente.

### Passo 5: Selezionare il Caso di Studio nel `.env`

```env
USE_CASE=<nome>
```

Il `FormalGateNode` e il `PlannerNode` si adattano **automaticamente**: il Planner riceve i tool scoperti sul server tramite function calling (la descrizione di `submit_plan` contiene `plan_description()`), e al prompt di base si accodano i `planner_hints` di `UseCaseConfig`. Se `USE_CASE` manca o il caso è incompleto, l'avvio si blocca elencando i casi disponibili.

### Provare il caso senza LLM

```bash
python use_cases/pillbox/run_scenario.py deploy      # carica i modelli (servizio libero)
python use_cases/pillbox/run_scenario.py run use_cases/pillbox/scenarios/M1.json
```

Vedi anche [Esempi](Esempi).
