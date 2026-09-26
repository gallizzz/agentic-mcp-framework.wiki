## Prerequisiti di Sistema
* Sistema Operativo Linux Ubuntu / Debian o ambiente WSL2.
* Java: OpenJDK JRE 17 o versione superiore (necessario per eseguire il motore Java di AsmetaS).
* Python: Python 3.10+ (con pacchetto di sistema python3-venv).
* Node.js: Node.js v18+ e tool npx installati sull'host.

## Setup e Avvio di AsmetaS-web-service

Seguire la guida nel [README.md](https://github.com/foselab/AsmetaS-web-service/blob/main/README.md) del progetto Asmetas-web-service

## Implementazione del Server MCP (agentic-mcp-framework)

Il server MCP fa da intermediario tra il protocollo JSON-RPC dell'architettura ad agenti e il backend REST di AsmetaS.

Aprire una seconda finestra di terminale:

```
cd ~/Documenti/Progetti/agentic-mcp-framework

# Attivazione dell'ambiente virtuale di progetto
source .venv/bin/activate

# Installazione SDK MCP e client HTTP
pip install "mcp>=1.0.0" httpx
```

## Collaudo Funzionale tramite MCP Inspector

Per collaudare i tool MCP prima dell'integrazione con i nodi LangGraph:
1. Eseguire l'MCP Inspector tramite `npx`:
   ```bash
   npx @modelcontextprotocol/inspector python3 mcp_server/asmetas/asmetas_mcp_server.py
   ```

2. **Flusso di Test raccomandato nell'Inspector**:
   - **Tool 1: `start_enforcer`**
     - Argomenti: `{"asm_name": "SafetyEnforcerModel.asm"}`
     - *Verifica*: Conferma dell'avvio e restituzione dell'`execution_id` di sessione.
   - **Tool 2: `sanitise_action` (Verdetto APPROVED)**
     - Argomenti: `{"inputAction": "IDLE", "rightLaneFree": "true"}`
     - *Verifica*: Verdetto `APPROVED` e azione inalterata (`IDLE`).
   - **Tool 3: `sanitise_action` (Verdetto VIOLATION)**
     - Argomenti: `{"inputAction": "FASTER", "rightLaneFree": "false"}`
     - *Verifica*: Verdetto `VIOLATION` con azione sanitizzata dal guard formale e relativo feedback informativo.
   - **Tool 4: `stop_enforcer`**
     - Argomenti: `{}`
     - *Verifica*: Chiusura corretta della sessione AsmetaS.

