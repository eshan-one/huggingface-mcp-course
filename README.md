# huggingface-mcp-course
Learning the Model Context Protocol (MCP) through the Hugging Face course with hands-on examples, notes, and projects.

## Day 1 — MCP Server Basics

Built a basic weather MCP server (`day-1/server.py`) demonstrating the three core MCP primitives:

- **Tools** — functions a client can invoke (e.g. `get_weather()`)
- **Resources** — URI-addressable data (e.g. `weather://location`)
- **Prompts** — reusable message templates

## Day 2 — MCP Clients

Learned how MCP **clients** connect to servers and how to run an agent that uses MCP tools.

- **MCP clients** — the counterpart to an MCP server; a client (e.g. an LLM app or agent runtime) connects to one or more servers over stdio or HTTP/SSE and calls their tools/resources/prompts.
- **Configuring an MCP client** — clients are configured via a JSON file describing which servers to launch and how (command, args, transport type). See `day-2/agent.json` for an example that wires up the Playwright MCP server.
- **Python virtual environment setup** — used `uv` to create and manage an isolated environment for the day-2 project:
  ```bash
  uv venv
  source .venv/bin/activate   # or .venv\Scripts\activate on Windows
  uv pip install <package>
  ```
- **Important commands**:
  ```bash
  uv venv                 # create a virtual environment
  uv pip install <pkg>    # install dependencies into the venv
  tiny-agents --version   # verify tiny-agents CLI is installed
  tiny-agents run agent.json   # run an agent defined by a config file
  ```
- **Running the agent** — used `tiny-agents run agent.json` (from `day-2/`) to launch an agent configured to talk to the Playwright MCP server, tying together client configuration + tool invocation end-to-end.
