## 1. Il Paradigma ReAct (Reasoning + Acting)

L'agente principale in [agent/react_agent.py](file:///home/galliz/Documenti/Progetti/agentic-mcp-framework/agent/react_agent.py) opera seguendo il ciclo **ReAct**. Il flusso di esecuzione si sviluppa iterativamente attraverso tre fasi principali:

1. **Ragionamento (Reasoning / Thought):** L'LLM (`gemini-3.8-flash`) riceve la query dell'utente (o lo stato corrente dell'esecuzione) e valuta se siano necessarie azioni esterne (tool) per soddisfare la richiesta.
2. **Azione (Acting / Action):** Se l'LLM decide di invocare un tool, l'agente esegue la richiesta appoggiandosi ai server MCP collegati.
3. **Osservazione (Observing / Observation):** L'output restituito dai tool viene reintrodotto nel contesto dell'LLM. Il modello elabora quindi un nuovo ragionamento a partire da questa osservazione, determinando se sia possibile generare la risposta finale o se sia necessaria un'ulteriore iterazione.

Durante l'esecuzione interattiva da console, è possibile tracciare questi passaggi:
* `🔧 [Tool Call]` rappresenta la fase di **Azione (Act)**.
* `📥 [Tool Output]` rappresenta la fase di **Osservazione (Observation)**.
* `🤖 Agent:` rappresenta la fase finale di **Ragionamento / Risposta (Reasoning / Response)**.

---

## 2. Integrazione dei Framework: LangChain & LangGraph

### LangChain (Livello API)
* Utilizzato per definire il wrapper del modello LLM (`ChatGoogleGenerativeAI`).
* Fornisce le interfacce per i messaggi (`HumanMessage`, `AIMessage`, `ToolMessage`).
* Converte dinamicamente gli strumenti dei server Model Context Protocol (MCP) in tool compatibili con l'ecosistema LangChain tramite `langchain-mcp-adapters`.

### LangGraph (Motore di Esecuzione)
* LangGraph è responsabile della gestione del loop ReAct, del routing tra nodi (LLM e Tools), dell'invocazione degli strumenti e del supporto alla persistenza dello stato in memoria.

---

## 3. Tool Discovery tramite MCP
L'integrazione dei tool è gestita dinamicamente tramite `MultiServerMCPClient`, che si connette ai server configurati mediante standard I/O (`stdio`). All'avvio dell'agente, il client recupera tutti i tool dichiarati dai server MCP attivi, consentendo di scalare l'infrastruttura registrando nuovi server senza dover modificare la logica interna dell'agente.