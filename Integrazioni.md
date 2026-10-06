# Integrazioni e Server MCP

Questa pagina descrive i server **Model Context Protocol (MCP)** attualmente integrati nel framework e fornisce una guida dettagliata per collegare nuovi ambienti o modelli formali.

---

## 1. Server MCP Inclusi nel Framework

Tutti i server MCP sono implementati utilizzando **FastMCP** ed eseguono come sottoprocessi isolati con comunicazione via standard input/output (`stdio`).

```text
mcp_server/
├── asmetas/
│   ├── asmetas_mcp_server.py   # Guardiano Formale (Bridge REST AsmetaS 8080)
│   └── agent-card.json         # Contratto Agent-to-Agent (A2A)
└── vehicle/
    ├── vehicle_mcp_server.py   # Attuatore dell'Ambiente Veicolo
    └── agent-card.json         # Contratto A2A dell'Ambiente
```

### 1.1 AsmetaS Formal Guard (`mcp_server/asmetas/`)
Fa da intermediario tra il protocollo MCP (JSON-RPC) e le API REST del server `AsmetaS@run.time` (porta 8080).

**Strumenti Esposti**:
| Tool | Parametri | Descrizione |
| :--- | :--- | :--- |
| `list_models` | Nessuno | Interroga AsmetaS ed elenca i modelli e le librerie registrate. |
| `upload_model` | `model_path: str` | Carica un file `.asm` multipart su AsmetaS e garantisce l'upload di `StandardLibrary.asm`. |
| `upload_library` | `library_path: str` | Carica librerie ausiliarie sul server. |
| `delete_model` | `asm_name: str` | Rimuove un modello dalla memoria del server. |
| `start_enforcer` | `asm_name: str` | Inizializza una sessione formale, gestendo eventuali sessioni sature. |
| `sanitise_action` | `monitored_variables: dict` | Esegue lo step formale di verifica/sanitizzazione dell'azione. |
| `stop_enforcer` | Nessuno | Termina la sessione di simulazione formale corrente. |

### 1.2 Vehicle Actuator Environment (`mcp_server/vehicle/`)
Rappresenta il sistema target concreto (l'ambiente fisico o il simulatore cinematico del veicolo).

**Strumenti Esposti**:
| Tool | Parametri | Descrizione |
| :--- | :--- | :--- |
| `execute_vehicle_action` | `action: str`, `speed_delta?: int`, `right_lane_free?: bool` | Esegue comandi di guida (`FASTER`, `SLOWER`, `KEEP`, `IDLE`, `STOP`, `LANE_RIGHT`, `LANE_LEFT`) con delta numerico personalizzabile. |
| `get_vehicle_telemetry` | Nessuno | Restituisce la telemetria attuale (velocità in km/h, corsia attuale, sensore corsia destra, ultima azione). |

---

## 2. Come Aggiungere un Nuovo Dominio / Ambiente

L'architettura pluggable permette di sostituire l'ambiente del veicolo con qualsiasi altro sistema critico in pochi semplici passaggi:

```mermaid
flowchart TD
    Step1["1. Modello Formale ASM<br/>(es. Drone Antincendio o Medico)"] --> Step2["2. Server MCP dell'Ambiente<br/>(Nuovo effettore e sensori)"]
    Step2 --> Step3["3. Contratto A2A<br/>(Nuovo agent-card.json)"]
    Step3 --> Step4["4. Configurazione .env<br/>(Puntatori e variabili)"]
```

### Passo 1: Definire il Modello Formale ASM
Colloca o seleziona il modello ASM desiderato in `AsmetaS-web-service/resources/models/`. Ad esempio:
* **`firefighter.asm`**: supervisione di un drone antincendio (sensori: temperatura, batteria critica, allarme; azioni: `GOHOME`, `SOUNDALARM`, `DONOTHING`).
* **`safePillbox.asm`**: distributore automatico di medicinali (sensori: orario, pillola saltata; azioni: `setNewTime`, `skipNextPill`).

### Passo 2: Creare il Server MCP dell'Ambiente
Crea una nuova cartella sotto `mcp_server/` (es. `mcp_server/drone/drone_mcp_server.py`) definendo i tool di percezione e attuazione con `FastMCP`:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("drone-actuator-environment")

@mcp.tool()
def execute_drone_action(action: str) -> str:
    # Attua l'azione fisica del drone (GOHOME, SOUNDALARM, ecc.)
    ...

@mcp.tool()
def get_drone_telemetry() -> str:
    # Restituisce batteria, temperatura, presenza persone
    ...
```

### Passo 3: Creare l'Agent Card (`agent-card.json`)
Definisci il contratto A2A (es. `mcp_server/drone/agent-card.json`):

```json
{
  "name": "DroneActuatorEnvironment",
  "version": "1.0.0",
  "type": "environment",
  "protocol": "mcp",
  "transport": "stdio",
  "entrypoint": {
    "command": "python",
    "args": ["mcp_server/drone/drone_mcp_server.py"]
  },
  "skills": [
    {"name": "execute_drone_action", "description": "Attua azioni sul drone."},
    {"name": "get_drone_telemetry", "description": "Legge telemetria e sensori."}
  ]
}
```

### Passo 4: Aggiornare il File `.env`
Imposta le nuove variabili nel file `.env`:

```env
ASMETA_MODEL_NAME=firefighter.asm
ENVIRONMENT_AGENT_CARD_PATH=mcp_server/drone/agent-card.json
DEFAULT_MONITORED_VARIABLES={"batteryCritical": "false"}
```

Il `FormalGateNode` e il `PlannerNode` si adatteranno **automaticamente** al nuovo ambiente senza dover modificare una singola riga di codice nel core LangGraph.

---

## 3. Pagine Correlate
* [Architettura & Framework](Architettura-&-Framework)
* [Federazione A2A e Contratti](Federazione-A2A-e-Contratti)
* [Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)
* [Esempi - Veicolo](Esempi-‐-Veicolo)
