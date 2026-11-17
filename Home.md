# Wiki

Documentazione di **agentic-mcp-framework**, l'architettura neuro-simbolica che integra **LangGraph**, il **Model Context Protocol (MCP)** e la verifica formale deterministica a runtime basata su **AsmetaS** (Abstract State Machines).

---

### Architettura
* **[Architettura](Architettura)**: core, enforcement, casi di studio, nodi LangGraph e flusso a runtime.
* **[Integrazione MCP](Integrazione-MCP)**: server MCP, tool, avvio fail-fast e schema enforcement con Pydantic.
* **[Preview-Based Runtime Enforcement](Preview-Based-Runtime-Enforcement)**: scheduler, preview su gemello, commit con ACK, limiti noti.
* **[Formal Verification con AsmetaS](Formal-Verification-con-AsmetaS)**: ASM, servizio REST e modelli del pillbox.

### Guide
* **[Nuovo Caso di Studio](Nuovo-Caso-di-Studio)**: come collegare un nuovo dominio.
* **[Esempi](Esempi)**: scenari del pillbox, tracce ed esperimenti senza LLM.
* **[Sessione Multi-Turno](Sessione-Multi-Turno)**: chat di 9 turni sullo stesso stato, con esito e traccia completa.

### Progetto
* **[Development Roadmap](Development-Roadmap)**: fasi completate, obiettivi e storia delle scelte.
