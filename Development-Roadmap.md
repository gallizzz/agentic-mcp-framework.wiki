# Roadmap di Sviluppo

Piano di sviluppo del framework con il tracciamento delle fasi completate e degli obiettivi futuri:

- [x] **Setup Architetturale:** Configurazione dell'ambiente Docker e containerizzazione del progetto.
- [x] **Toy Example (Echo & Petstore):** Test iniziale del protocollo MCP per la connessione di tool esterni su standard I/O.
- [x] **CLI Interattiva & UI Formatter:** Terminale interattivo con formattazione Rich pulita, disaccoppiata in `cli_formatter.py`.
- [x] **Integrazione LangGraph (Formal Gate):** Grafo con i nodi `PlannerNode` e `FormalGateNode` e routing condizionale.
- [x] **Agnosticità del Formal Gate:** Nessuna logica di dominio hardcoded nel core; il dominio arriva da `UseCaseConfig`.
- [x] **Semplificazione dell'integrazione:** Rimozione della federazione A2A (Agent Card).
- [x] **Supporto Multi-Caso di Studio:** Separazione tra motore generico (`core/`) e casi di studio (`use_cases/<nome>/`) configurati tramite `UseCaseConfig` e selezionati con `USE_CASE`.
- [x] **Gate Fail-Closed:** Bypass consentito solo ai tool annotati `readOnlyHint`, una sola azione verificata per risposta e limite di passi per turno.
- [x] **Framework di enforcement (`enforcement/`):** Più sessioni AsmetaS orchestrate senza AsmetaComp, preview su gemello isolato, commit con conferma (ACK) e facciata MCP generica (`submit_plan`, `get_system_state`, `get_plan_status`).
- [x] **Caso di studio Pillbox:** Binding, configurazione di enforcement e scenari M1, M2-A, M2-B e M2-C eseguibili anche senza LLM (`run_scenario.py`).
- [x] **Modelli in `resources/`:** I modelli ASM stanno nel repository e il server MCP del caso di studio li carica all'avvio su AsmetaS.
- [x] **Architettura PGA:** Il Formal Gate è unico e lavora solo in modalità `submit`: la verifica e l'esecuzione avvengono nel server MCP del caso di studio.
- [x] **Rimozione del caso Veicolo:** Eliminati il caso `vehicle`, la modalità `sanitise`, l'`EnvironmentNode`, l'adattatore MCP di AsmetaS (`core/mcp_server/`) e il contratto `SanitiseResult`.
- [x] **Ricerca deterministica della correzione:** `scheduler.asm` cerca l'orario ammissibile più vicino con un ciclo in un solo passo ASM (`r_FindClosestCorrection`) al posto del `choose` non deterministico. Verificato in chat: la correzione su finestra `[0, 1439]` passa da oltre 30 s (timeout) a circa 1 s.
- [ ] **Estensione Multi-Dominio:** Integrazione di un secondo caso di studio, per validare l'indipendenza di `core/` ed `enforcement/` dal dominio.
- [ ] **Web UI / Dashboard:** Interfaccia grafica opzionale (es. Streamlit o FastAPI WebSockets) affiancata alla CLI terminale.

---

## Storia delle scelte

- **Design iniziale (superato):** coordinatore tradotto in Python e gemello in memoria dietro un'interfaccia `PreviewSystem`, con un nodo `preview_gate` in LangGraph.
- **Indicazioni della professoressa (ottobre 2026):**
  - procedere in modo incrementale;
  - logica tutta negli ASM, Python solo orchestratore, nessun AsmetaComp; prototipo di riferimento `PGA_Simple`;
  - Formal Gate come nodo LangGraph che parla con il server MCP, enforcement esterno a LangGraph;
  - modelli in `resources/` con un file di configurazione, come in `medicine_reminder_example` di AsmetaS-web-service;
  - mantenere l'esecutore di scenari JSON per gli esperimenti.
- **Implementazione:** fasi 0-4 del branch `feat/implement-pga-architecture` (regole del progetto, import del prototipo, server MCP, gate in modalità `submit`, prove in chat).
