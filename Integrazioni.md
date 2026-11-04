# Integrazioni e Server MCP

Questa pagina descrive i server **Model Context Protocol (MCP)** attualmente integrati nel framework e fornisce una guida dettagliata per collegare nuovi casi di studio (ambienti e modelli formali).

---

## 1. Server MCP Inclusi nel Framework

Tutti i server MCP sono implementati con l'SDK MCP ufficiale (`MCPServer`, con fallback su `FastMCP` nelle versioni precedenti) ed eseguono come sottoprocessi isolati con comunicazione via standard input/output (`stdio`).

```text
core/
└── mcp_server/
    └── asmetas_mcp_server.py   # Guardiano Formale (Bridge REST verso AsmetaS, porta 8080)
use_cases/
└── vehicle/
    ├── config.py               # UseCaseConfig del caso di studio
    └── vehicle_mcp_server.py   # Attuatore dell'Ambiente Veicolo
```

Il server AsmetaS fa parte del **core** ed è comune a tutti i casi di studio; il server dell'ambiente appartiene invece al singolo caso di studio.

### 1.1 AsmetaS Formal Guard (`core/mcp_server/asmetas_mcp_server.py`)
Fa da intermediario tra il protocollo MCP (JSON-RPC) e le API REST del server `AsmetaS@run.time` (variabile `ASMETAS_URL`, default `http://localhost:8080`).

**Strumenti Esposti**:
| Tool | Parametri | Descrizione |
| :--- | :--- | :--- |
| `list_models` | Nessuno | Interroga AsmetaS ed elenca i modelli e le librerie registrate. Usato all'avvio per verificare che il modello del caso di studio sia presente. |
| `delete_model` | `asm_name: str` | Rimuove un modello dalla memoria del server. |
| `start_enforcer` | `asm_name: str` | Inizializza una sessione formale; se AsmetaS restituisce un ID non valido (es. container saturo) ferma le sessioni in esecuzione e riprova. |
| `sanitise_action` | `monitored_variables: dict` | Esegue uno step formale e confronta `outAction` con `inputAction`, restituendo il verdetto `APPROVED` / `VIOLATION`. |
| `stop_enforcer` | Nessuno | Termina la sessione di simulazione formale corrente. |

> [!NOTE]
> L'adattatore non espone tool di caricamento: i modelli ASM e le librerie elencati in `asm_sources` vengono caricati dall'agente all'avvio con `enforcement/deploy.py`, prima di aprire la sessione formale.

**Resilienza della sessione**:
* L'ID di esecuzione viene persistito in `ASMETAS_SESSION_FILE` (default `/tmp/asmetas_session.json`).
* Se non esiste una sessione attiva, `sanitise_action` la riavvia in modo trasparente usando `ASMETA_MODEL_NAME`, passato dall'agente.
* Se uno step restituisce HTTP 404/500 (sessione scaduta o crash), la sessione viene ricreata e lo step ripetuto una volta.

### 1.2 Vehicle Actuator Environment (`use_cases/vehicle/vehicle_mcp_server.py`)
Rappresenta il sistema target concreto (il simulatore cinematico del veicolo). Lo stato del veicolo è persistito in `VEHICLE_STATE_FILE` (default `/tmp/vehicle_state.json`).

**Strumenti Esposti**:
| Tool | Parametri | Read-only | Descrizione |
| :--- | :--- | :---: | :--- |
| `execute_vehicle_action` | `action: Literal[...]`, `speed_delta?: int`, `right_lane_free?: bool` | ❌ | Esegue comandi di guida (`FASTER`, `SLOWER`, `STOP`, `KEEP`, `IDLE`, `LANE_RIGHT`, `LANE_LEFT`, `CHANGE_LANE`) con delta numerico personalizzabile (default 20 km/h). |
| `get_vehicle_telemetry` | Nessuno | ✅ (`readOnlyHint`) | Restituisce la telemetria attuale (velocità in km/h, corsia attuale, sensore corsia destra, ultima azione). |

---

## 2. Come Aggiungere un Nuovo Caso di Studio

L'architettura pluggable permette di sostituire l'ambiente del veicolo con qualsiasi altro sistema critico senza modificare il codice in `core/`:

```mermaid
flowchart TD
    Step1["1. Server MCP dell'Ambiente<br/>(use_cases/&lt;nome&gt;/…)"] --> Step2["2. UseCaseConfig<br/>(use_cases/&lt;nome&gt;/config.py)"]
    Step2 --> Step3["3. Modello ASM<br/>(resources/models/)"]
    Step3 --> Step4["4. USE_CASE=&lt;nome&gt;<br/>(.env)"]
```

### Passo 1: Creare il Server MCP dell'Ambiente
Crea una nuova cartella sotto `use_cases/` (es. `use_cases/drone/drone_mcp_server.py`) definendo i tool di percezione e attuazione:

```python
from typing import Literal
from mcp.server.fastmcp import FastMCP
from mcp.types import ToolAnnotations

mcp = FastMCP("DroneActuatorServer")

@mcp.tool()
def execute_drone_action(action: Literal["GOHOME", "SOUNDALARM", "DONOTHING"]) -> str:
    # Tool attuativo: passa SEMPRE dal Formal Gate
    ...

@mcp.tool(annotations=ToolAnnotations(readOnlyHint=True))
def get_drone_telemetry() -> str:
    # Tool di sola lettura: bypassa il Formal Gate
    ...

if __name__ == "__main__":
    mcp.run()
```

Regole da rispettare:
* I tool attuativi devono avere un argomento d'azione chiamato `inputAction`, `action`, `command` o `operation`: il gate lo usa come `inputAction` dell'ASM. Un tool non read-only senza questo argomento viene **bloccato** (fail-closed).
* Annota i tool di sola lettura con `ToolAnnotations(readOnlyHint=True)`. Per server MCP di terze parti senza annotazioni, elenca i tool read-only nella variabile `READ_ONLY_TOOLS` (separati da virgola).
* Gli altri argomenti primitivi dei tool diventano variabili monitorate dell'ASM, convertite da `snake_case` a `camelCase`.

### Passo 2: Definire `UseCaseConfig`
Crea `use_cases/drone/config.py`:

```python
from pathlib import Path
import sys
from core.config import UseCaseConfig

USE_CASE_DIR = Path(__file__).resolve().parent
RESOURCES_DIR = USE_CASE_DIR.parents[1] / "resources"

USE_CASE = UseCaseConfig(
    asm_model_name="firefighter.asm",
    asm_sources=[RESOURCES_DIR / "models" / "firefighter.asm",
                 RESOURCES_DIR / "libraries" / "StandardLibrary.asm"],
    environment_mcp_command=[sys.executable, str(USE_CASE_DIR / "drone_mcp_server.py")],
    default_safe_action="GOHOME",
    action_mapping={},
    default_monitored_variables={"batteryCritical": "false"},
    gate_policy="shielding",
    error_policy="fail_safe",
)
```

`default_safe_action` deve essere accettata sia dal server dell'ambiente sia dal dominio `inputAction` del modello ASM.

### Passo 3: Aggiungere il Modello Formale ASM
Metti il modello in `resources/models/` ed elencalo in `asm_sources`, insieme ai file che importa: l'agente li carica su [`AsmetaS-web-service`](https://github.com/foselab/AsmetaS-web-service) all'avvio. Il modello deve importare la libreria con `import StandardLibrary`, perché viene caricata nella stessa cartella dei modelli. Il modello deve esporre la variabile monitorata `inputAction` e la variabile di output `outAction`. Esempi di modelli candidati:
* **`firefighter.asm`**: supervisione di un drone antincendio (sensori: temperatura, batteria critica, allarme; azioni: `GOHOME`, `SOUNDALARM`, `DONOTHING`).
* **`safePillbox.asm`**: distributore automatico di medicinali (sensori: orario, pillola saltata; azioni: `setNewTime`, `skipNextPill`).

Se il server è libero, l'agente carica tutti i file sostituendo quelli omonimi; se ha sessioni attive carica solo quelli mancanti. Verifica poi con `list_models` che il modello sia presente e, in caso contrario, si arresta con un errore esplicito.

Questi passi valgono per la modalità `sanitise`. Per un caso in modalità `submit`, vedi [Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement).

### Passo 4: Selezionare il Caso di Studio nel `.env`

```env
USE_CASE=drone
```

Il `FormalGateNode` e il `PlannerNode` si adatteranno **automaticamente** al nuovo ambiente: il prompt di sistema viene generato a partire dai tool scoperti e il gate legge mapping, default e politiche dal `UseCaseConfig`.

---
