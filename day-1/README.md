# Day 1: Introduction to Model Context Protocol (MCP)

## Overview

This directory contains a basic introduction to the Model Context Protocol (MCP) using a Weather Service example. The example demonstrates three core MCP features: **Tools**, **Resources**, and **Prompts**.

## What is MCP?

The Model Context Protocol is a standardized protocol that allows AI models to interact with external tools, data sources, and services. It enables applications to extend AI capabilities by providing:

- **Tools** — Functions that AI models can call to perform actions
- **Resources** — Data or services accessible via URI patterns
- **Prompts** — Templates that guide AI models on how to respond

## Project Structure

```
day-1/
├── main.py          # Basic "Hello World" example
├── server.py        # MCP server with Weather Service implementation
├── pyproject.toml   # Project configuration
└── .python-version  # Python 3.12 specification
```

## Running the Server

### Prerequisites

Ensure you have Python 3.12 and the virtual environment activated:

```bash
source .venv/bin/activate
```

### Start the MCP Server

```bash
python server.py
```

The server will start and listen for MCP client connections via STDIO transport.

## Weather Service API

The example server exposes the following MCP features:

### 1. Tool: `get_weather`

A callable function that retrieves weather information for a specified location.

**Signature:**
```python
def get_weather(location: str) -> str
```

**Example Call:**
```
get_weather("New York")
→ "Weather in New York: Sunny, 72°F"
```

### 2. Resource: `weather://{location}`

URI-based resources that provide weather data in a structured format.

**Example Resource:**
```
weather://New York
→ {
    "uri": "weather://New York",
    "mimeType": "text/plain",
    "text": "Weather data for New York: Sunny, 72°F"
  }
```

### 3. Prompt: `weather_report`

A prompt template that instructs AI models how to generate weather reports.

**Example:**
```
You are a weather reporter. Weather report for New York?
```

## Testing with MCP Inspector

The MCP Inspector (v0.22.0+) provides a GUI for testing MCP servers. It allows you to:

1. **List Resources** — View all available resources
2. **Call Tools** — Execute tool functions
3. **View Prompts** — See prompt templates
4. **Inspect History** — Review all interactions

### Screenshot: MCP Inspector in Action

![MCP Inspector v0.22.0](./mcp-inspector-demo.png)

The screenshot shows the MCP Inspector successfully connected to the Weather Service server, demonstrating:

- **Connection Status:** Connected via STDIO transport
- **Resources Tab:** Shows the `weather_resource` template available
- **Resource Example:** Displays `weather://New York` resource with actual weather data
- **Server Configuration:** Shows how to run the server using `uv run --with mcp mcp run server.py`
- **History:** Logs all interactions (e.g., `resources/read`)

## Implementation Details

### FastMCP Framework

The server uses the `FastMCP` framework for rapid prototyping:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Weather Service")

@mcp.tool()
def get_weather(location: str) -> str:
    return f"Weather in {location}: Sunny, 72°F"

@mcp.resource("weather://{location}")
def weather_resource(location: str) -> str:
    return f"Weather data for {location}: Sunny, 72°F"

@mcp.prompt()
def weather_report(location: str) -> str:
    return f"You are a weather reporter. Weather report for {location}?"
```

### Key Components

- **Decorators:** FastMCP provides `@mcp.tool()`, `@mcp.resource()`, and `@mcp.prompt()` decorators
- **Type Hints:** Python type hints define tool parameters and return types
- **Docstrings:** Descriptions are pulled from function docstrings

## Next Steps

After mastering this example, you can:

1. **Add More Tools** — Implement tools for different services (database queries, API calls, etc.)
2. **Complex Resources** — Create resources with nested data structures
3. **Authentication** — Add security layers and authentication mechanisms
4. **Client Integration** — Build AI applications that use these MCP servers

## Debugging

To see detailed MCP protocol interactions, enable debug logging:

```bash
RUST_LOG=debug python server.py
```

## Resources

- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [FastMCP Documentation](https://github.com/modelcontextprotocol/python-sdk)
- [Hugging Face MCP Course](https://huggingface.co/course/)
