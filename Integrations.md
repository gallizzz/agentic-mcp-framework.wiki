# Integrations

The framework connects to Model Context Protocol (MCP) servers to expose tools to the agent. Below are the integrations currently available:

### 1. Echo MCP Server
A simple local server to test the base configuration. Source code: [echo_mcp_server.py](../mcp_server/echo_mcp_server.py)

Exposes a single tool:
* `echo_message`: Prints the agent's message back to the stdout.

### 2. Swagger Petstore MCP Server
A complete REST API wrapper for `petstore.swagger.io` written with **FastMCP** and `requests`. Source code: [petstore_mcp_server.py](../mcp_server/petstore_mcp_server.py)

It exposes the following tools:
* `get_store_inventory`: Get status-based pet inventory counts.
* `find_pets_by_status`: Find pets matching status (`available`, `pending`, `sold`).
* `get_pet_by_id`: Fetch pet details by numeric ID.
* `add_pet`: Add a new pet to the database.
* `delete_pet`: Delete a pet by its numeric ID.
