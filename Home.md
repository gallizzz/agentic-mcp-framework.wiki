# Wiki

Documentazione ufficiale e guida tecnica completa di **agentic-mcp-framework**, l'architettura neuro-simbolica che integra **LangGraph**, il **Model Context Protocol (MCP)** e la verifica formale deterministica a runtime basata su **AsmetaS** (Abstract State Machines).

---

## Indice dei Contenuti

### 📐 Architettura & Fondamenti
* **[Architettura & Framework](Architettura-&-Framework)**:
  - Il pattern neuro-simbolico (Proposer-Verifier).
  - Ciclo decisionale e topologia LangGraph.
  - I nodi core: `PlannerNode`, `FormalGateNode`, `EnvironmentNode`.
  - Disaccoppiamento della UI (`cli_formatter.py`).

* **[Federazione A2A e Contratti](Federazione-A2A-e-Contratti)**:
  - Il protocollo Model Context Protocol (MCP) come bus di trasporto.
  - Contratti Agent-to-Agent (`agent-card.json`).
  - Dynamic discovery, skill handshake e validazione a runtime Pydantic.
  - Differenza tra nodi interni (*In-Process*) e server esterni (*Out-of-Process*).

* **[Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)**:
  - Teoria delle Abstract State Machines (ASM).
  - Variabili monitorate, controllate e uscite.
  - Il microservizio REST `AsmetaS@run.time` su porta 8080.
  - Analisi matematica del modello `SafetyEnforcerModel.asm` (la regola *Keep Right*).
  - Agnosticità del `FormalGateNode` rispetto all'ambiente.

---

### 🔌 Integrazioni & Setup
* **[Integrazioni e Server MCP](Integrazioni)**:
  - Dettaglio dei server `asmetas_mcp_server.py` e `vehicle_mcp_server.py`.
  - Guida passo-passo per aggiungere nuovi domini (es. drone `firefighter` o medicinale `safePillbox`).
* **[Setup e Validazione End-to-End](Setup-e-Validazione-End‐to‐End-di-AsmetaS-Runtime-&-Server-MCP)**:
  - Installazione prerequisiti Java e Python.
  - Collaudo funzionale tramite MCP Inspector (`npx @modelcontextprotocol/inspector`).

---

### 🧪 Casi d'Uso ed Esempi
* **[Esempi e Scenari](Esempi)**:
  - Panoramica degli scenari disponibili.
* **[Esempi - Scenario Veicolo](Esempi-‐-Veicolo)**:
  - Tracce di esecuzione reali, screenshot e spiegazione dei log.
  - Bypass del Gate su telemetria.
  - Delta di velocità numerico.
  - Intervento di Formal Shielding su violazioni formali.
  - Analisi del comportamento sulle manovre di corsia.

---

### 🗺️ Roadmap
* **[Development Roadmap](Development-Roadmap)**:
  - Stato di avanzamento dello sviluppo e prossimi rilasci.