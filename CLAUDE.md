# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a learning project for the Hugging Face Model Context Protocol (MCP) course. The project implements hands-on examples of MCP concepts, starting with a basic weather service example that demonstrates tools, resources, and prompts.

## Architecture

The project is organized by daily lessons in separate directories (e.g., `day-1/`). Each lesson typically contains:

- **main.py** — Standalone example scripts for testing individual concepts
- **server.py** — MCP server implementations demonstrating tools, resources, and prompts
- **pyproject.toml** — Project configuration and dependencies

### Key MCP Concepts

- **Tools** — Functions that MCP clients can invoke to perform actions (e.g., `get_weather()`)
- **Resources** — URI-based data that clients can access via the MCP protocol (e.g., `weather://location`)
- **Prompts** — Template messages that guide AI models in how to respond

The current example (`day-1/server.py`) demonstrates all three with a weather service.

## Environment Setup

The project uses Python 3.12 with the `uv` package manager:

- **Virtual environment:** `day-1/.venv/`
- **Python version:** 3.12 (enforced by `.python-version`)
- **Package manager:** uv

To work with the project, activate the venv:

```bash
source day-1/.venv/bin/activate  # or use python -m venv if needed
```

## Running the Project

**Run the main script:**
```bash
python day-1/main.py
```

**Run the MCP server:**
```bash
python day-1/server.py
```

The server will start and be ready to accept MCP connections. Use `uvicorn` or an MCP client to interact with it.

## Dependencies

Dependencies are defined in `day-1/pyproject.toml`. Key packages include:

- **mcp** — The Model Context Protocol SDK (used in server.py)
- **uvicorn** — ASGI server for running MCP servers
- **pydantic** — Data validation library
- **typer** — CLI framework for building command-line tools

To add new dependencies, update `day-1/pyproject.toml` and reinstall with `uv pip install -e .` or using uv's native commands.

## Development Notes

- **Lesson organization:** Each day's work is self-contained in its own directory
- **MCP server pattern:** Uses `FastMCP` for rapid prototyping with minimal boilerplate
- **Testing:** Currently no formal test framework; examples are tested manually
- **Code style:** No linters or formatters currently enforced; follow PEP 8 conventions

## Resources

- MCP Specification: https://spec.modelcontextprotocol.io/
- Hugging Face MCP Course: Part of the Hugging Face learning materials
