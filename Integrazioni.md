# Integrazioni

Il framework si connette ai server basati su Model Context Protocol (MCP) per esporre tool all'agente. Di seguito sono elencate le integrazioni attualmente disponibili:

### 1. Echo MCP Server

Un semplice server locale per testare la configurazione di base. Codice sorgente: [[echo_mcp_server.py](https://www.google.com/search?q=../mcp_server/echo_mcp_server.py&utm_source=gemini)](https://www.google.com/search?q=../mcp_server/echo_mcp_server.py&utm_source=gemini)

Espone un singolo tool:

* `echo_message`: Restituisce in output sullo standard output il messaggio inviato dall'agente.

### 2. Swagger Petstore MCP Server

Un wrapper REST API completo per `petstore.swagger.io`, sviluppato con **FastMCP** e `requests`. Codice sorgente: [[petstore_mcp_server.py](https://www.google.com/search?q=../mcp_server/petstore_mcp_server.py&utm_source=gemini)](https://www.google.com/search?q=../mcp_server/petstore_mcp_server.py&utm_source=gemini)

Espone i seguenti tool:

* `get_store_inventory`: Ottiene il conteggio degli animali presenti nell'inventario in base allo stato.
* `find_pets_by_status`: Cerca gli animali filtrandoli per stato (`available`, `pending`, `sold`).
* `get_pet_by_id`: Recupera i dettagli di un animale tramite ID numerico.
* `add_pet`: Aggiunge un nuovo animale al database.
* `delete_pet`: Elimina un animale tramite il suo ID numerico.

### 3. AsmetaS Formal Guard MCP Server

Un wrapper per il simulatore a runtime di Abstract State Machines [AsmetaS@run.time](https://github.com/foselab/AsmetaS-web-service). Funziona come guardia deterministica per validare e sanitizzare le azioni proposte dall'agente rispetto alle regole e agli invarianti formali del modello ASM.

Espone i seguenti tool:

* `start_enforcer`: Inizializza una sessione di simulazione caricando uno specifico modello ASM (`.asm`) sul backend di runtime.
* `sanitise_action`: Invia le variabili monitorate e l'azione candidata al simulatore formale, restituendo il verdetto di approvazione (`APPROVED`) oppure l'azione corretta/sanitizzata (`VIOLATION`) in caso di violazione delle proprietà di sicurezza.
* `stop_enforcer`: Arresta la sessione attiva di simulazione liberando le risorse allocate sul server.

Setup: [Setup e Validazione End‐to‐End di AsmetaS Runtime & Server MCP](https://github.com/gallizzz/agentic-mcp-framework/wiki/Setup-e-Validazione-End%E2%80%90to%E2%80%90End-di-AsmetaS-Runtime-&-Server-MCP)
