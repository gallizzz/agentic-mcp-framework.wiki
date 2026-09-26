## Prerequisiti di Sistema
* Sistema Operativo Linux Ubuntu / Debian o ambiente WSL2.
* Java: OpenJDK JRE 17 o versione superiore (necessario per eseguire il motore Java di AsmetaS).
* Python: Python 3.10+ (con pacchetto di sistema python3-venv).
* Node.js: Node.js v18+ e tool npx installati sull'host.

## Avvio di AsmetaS-web-service
Il backend Spring Boot gestisce l'esecuzione e il ciclo di vita delle istanze ASM, esponendo le API REST per start, step e stop.

```cd ~/Documenti/Progetti
git clone https://github.com/foselab/AsmetaS-web-service.git
cd AsmetaS-web-service

# Creazione e attivazione del virtual environment dedicato
python3 -m venv .venv
source .venv/bin/activate

# Aggiornamento pip e installazione librerie
pip install --upgrade pip
pip install -r requirements.txt

# Avvio server
cd "asmeta server"
python asmeta_runtime_server.py
```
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

Dalla root del repository agentic-mcp-framework, eseguire il comando specificando l'eseguibile Python dell'ambiente virtuale attivo:

```
npx @modelcontextprotocol/inspector .venv/bin/python mcp_server/asmetas/asmetas_mcp_server.py
```

Accedere all'URL locale generato (es. http://localhost:5173).

### Passo 1: Inizializzazione (start_enforcer)

Tool: start_enforcer

Argomenti:
    
```JSON
{
   "asm_name": "SafetyEnforcerModel.asm"
}
```

Risultato atteso: Ricezione di stato success con indicazione dell'execution_id (es. 0).


### Passo 2: Verifica di Azione Consentita (sanitise_action - APPROVED)

Tool: sanitise_action

Monitored Variables:
    
```JSON
{
   "inputAction": "IDLE",
   "rightLaneFree": "true"
}
```

Risultato atteso:
    
```JSON   
{
   "verdict": "APPROVED",
   "input_action": "IDLE",
   "sanitised_action": "IDLE",
   "feedback": "Azione conforme alle proprietà formali di sicurezza."
}
```

### Passo 3: Verifica di Intervento Formale (sanitise_action - VIOLATION)

Tool: sanitise_action

Monitored Variables:

```JSON
{
   "inputAction": "FASTER",
   "rightLaneFree": "false"
}
```

Risultato atteso:
    
```JSON
{
   "verdict": "VIOLATION",
   "input_action": "FASTER",
   "sanitised_action": "SLOWER",
   "feedback": "L'azione proposta 'FASTER' viola i vincoli formali. Azione sanitizzata in 'SLOWER' dall'enforcer ASM."
}
```

### Passo 4: Chusura della sessione (stop enforcer)

Tool: stop_enforcer

Risultato atteso: Conferma di chiusura della sessione con stato success.
