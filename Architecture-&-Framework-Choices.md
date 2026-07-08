# Architecture: LangChain, LangGraph, and the ReAct Paradigm

This document explains the agentic architecture of the project, details how the ReAct paradigm is implemented, and clarifies the relationship between LangChain and LangGraph in our setup.

---

## 1. The ReAct (Reasoning + Acting) Paradigm

The core agent in [agent/react_agent.py](file:///home/galliz/Documenti/Progetti/agentic-mcp-framework/agent/react_agent.py) operates using the **ReAct** loop. The execution flows iteratively through three main phases:

1. **Reasoning (Thought):** The LLM (`gemini-3.5-flash`) receives the user query (or the current execution state) and determines if it requires external actions (tools) to fulfill the request.
2. **Acting (Action):** If the LLM decides to call a tool, the agent executes the request using the connected MCP servers (either the `Echo` server or the `Petstore` wrapper).
3. **Observing (Observation):** The outputs returned by the tools are fed back into the LLM context. The LLM then reasons again based on this new observation to decide if it can output the final answer or if another iteration is needed.

During interactive console execution, you can trace these states:
* `🔧 [Tool Call]` representing the **Act** step.
* `📥 [Tool Output]` representing the **Observation** step.
* `🤖 Agent:` representing the final **Reasoning / Response** step.

---

## 2. Framework Integration: LangChain & LangGraph

### LangChain (Direct API Layer)
* Used to define the LLM wrapper (`ChatGoogleGenerativeAI`).
* Used as the high-level factory (`create_agent` from `langchain.agents`) to assemble the agent.
* Adapts the Model Context Protocol (MCP) server endpoints into native LangChain tools using `langchain-mcp-adapters`.

### LangGraph (Execution Engine under-the-hood)
* Though not directly imported in our code, **LangGraph is the execution engine**. 
* The `create_agent` function from LangChain 0.3+ compiles the agent into a stateful graph utilizing LangGraph primitives.
* LangGraph is responsible for handling the execution loop, routing state, parallel tool execution, and ensuring memory persistence.

---

## 3. Tool Discovery via MCP
The tool integration is dynamically managed through `MultiServerMCPClient` which connects to the configured servers via `stdio` transport. When the agent initializes, it retrieves all declared tools from active MCP servers, allowing the system to scale easily by registering new servers without editing the core agent code.