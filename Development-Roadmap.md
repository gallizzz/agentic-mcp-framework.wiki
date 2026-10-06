# Roadmap di Sviluppo

Piano di sviluppo del framework con il tracciamento delle fasi completate e degli obiettivi futuri:

- [x] **Setup Architetturale:** Configurazione dell'ambiente Docker e containerizzazione del progetto.
- [x] **Toy Example (Echo & Petstore):** Test iniziale del protocollo MCP per la connessione di tool esterni su standard I/O.
- [x] **CLI Interattiva & UI Formatter:** Terminale interattivo con formattazione Rich pulita, disaccoppiata in `cli_formatter.py`.
- [x] **Server MCP AsmetaS:** Server `FastMCP` per il microservizio Java Spring Boot di AsmetaS con ciclo di vita completo (`list_models`, `upload_model`, `upload_library`, `start_enforcer`, `sanitise_action`, `stop_enforcer`).
- [x] **Server MCP Veicolo:** Simulatore cinematico dell'ambiente con supporto a comandi discreti e delta numerici di velocità (`speed_delta`).
- [x] **Integrazione LangGraph (Formal Gate):** Grafo con nodi atomici (`PlannerNode`, `FormalGateNode`, `EnvironmentNode`) e routing condizionale.
- [x] **Agnosticità del Formal Gate:** Rimozione di qualsiasi logica hardcoded di dominio o dipendenza da filesystem; normalizzazione dinamica snake/camel-case.
- [x] **Federazione A2A (Agent Card):** Validazione contrattuale runtime Pydantic (`SanitiseContractResult`), dynamic discovery e skill handshake.
- [x] **Showcase Neuro-simbolico:** Test e validazione end-to-end con scenari di verifica formale e formal shielding in tempo reale.
- [ ] **Estensione Multi-Dominio:** Integrazione del modello definitivo.
- [ ] **Web UI / Dashboard:** Interfaccia grafica opzionale (es. Streamlit o FastAPI WebSockets) affiancata alla CLI terminale.