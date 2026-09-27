# Roadmap di Sviluppo

Di seguito è riportato il piano di sviluppo del framework, con il tracciamento delle fasi completate e degli obiettivi futuri:

- [x] **Setup Architetturale:** Configurazione dell'ambiente Docker e definizione dell'architettura di base del progetto.
- [x] **Toy Example (Echo):** Comunicazione iniziale tra agente e server MCP locale tramite un semplice script di "echo".
- [x] **Petstore API Wrapper:** Sviluppo di un server MCP dedicato che incapsula le API REST di `petstore.swagger.io`.
- [x] **CLI Interattiva:** Agente da riga di comando per gestire richieste dinamiche dell'utente con formattazione pulita degli output.
- [x] **ASM Wrapper (AsmetaS Formal Guard):** Sviluppo e collaudo del server MCP per incapsulare le API REST di `AsmetaS-web-service` (`start_enforcer`, `sanitise_action`, `stop_enforcer`).
- [ ] **Integrazione LangGraph (Formal Gate):** Inserimento del server MCP di AsmetaS nel grafo agentico come nodo deterministico di guardia e sanitizzazione delle azioni.

`Planner (LLM) ---> Formal Gate (Asmetas) ---> Environment (Action)`

- [ ] **Showcase Neuro-simbolico:** Test e benchmark completi sull'interazione end-to-end tra LLM e simulatore formale ASM su scenari critici.