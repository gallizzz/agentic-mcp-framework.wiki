# Roadmap di Sviluppo

Piano di sviluppo del framework con il tracciamento delle fasi completate e degli obiettivi futuri:

- [x] **Setup Architetturale:** Configurazione dell'ambiente Docker e containerizzazione del progetto.
- [x] **Toy Example (Echo & Petstore):** Test iniziale del protocollo MCP per la connessione di tool esterni su standard I/O.
- [x] **CLI Interattiva & UI Formatter:** Terminale interattivo con formattazione Rich pulita, disaccoppiata in `cli_formatter.py`.
- [x] **Server MCP AsmetaS:** Adattatore MCP per il microservizio Java di AsmetaS (`list_models`, `delete_model`, `start_enforcer`, `sanitise_action`, `stop_enforcer`) con recupero automatico della sessione.
- [x] **Server MCP Veicolo:** Simulatore cinematico dell'ambiente con supporto a comandi discreti e delta numerici di velocità (`speed_delta`).
- [x] **Integrazione LangGraph (Formal Gate):** Grafo con nodi atomici (`PlannerNode`, `FormalGateNode`, `EnvironmentNode`) e routing condizionale.
- [x] **Agnosticità del Formal Gate:** Rimozione di qualsiasi logica hardcoded di dominio o dipendenza da filesystem; normalizzazione dinamica snake/camel-case.
- [x] **Schema Enforcement Pydantic:** Validazione runtime delle risposte di AsmetaS (`SanitiseResult`).
- [x] **Showcase Neuro-simbolico:** Test e validazione end-to-end con scenari di verifica formale e formal shielding in tempo reale.
- [x] **Semplificazione dell'integrazione:** Rimozione della federazione A2A (Agent Card).
- [x] **Supporto Multi-Caso di Studio:** Separazione tra motore generico (`core/`) e casi di studio (`use_cases/<nome>/`) configurati tramite `UseCaseConfig` e selezionati con `USE_CASE`.
- [x] **Gate Fail-Closed:** Bypass consentito solo ai tool dichiarati read-only (`readOnlyHint` / `READ_ONLY_TOOLS`), una sola azione verificata per risposta e limite di passi per turno.
- [x] **Framework di enforcement e modalità `submit`:** Caso di studio `pillbox` con più sessioni AsmetaS, preview su gemello, commit con conferma e Formal Gate in modalità `submit`.
- [x] **Modelli in `resources/`:** I modelli ASM stanno nel repository e l'agente li carica all'avvio per entrambi i casi di studio, che si avviano allo stesso modo.
- [ ] **Estensione Multi-Dominio:** Integrazione del modello definitivo come nuovo caso di studio.
- [ ] **Web UI / Dashboard:** Interfaccia grafica opzionale (es. Streamlit o FastAPI WebSockets) affiancata alla CLI terminale.
