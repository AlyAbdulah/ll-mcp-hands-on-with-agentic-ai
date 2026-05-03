# MCP: Hands-On with Agentic AI

Course project from the LinkedIn Learning course [**Model Context Protocol (MCP): Hands-On with Agentic AI**](https://www.linkedin.com/learning/model-context-protocol-mcp-hands-on-with-agentic-ai/).

## About

This repository contains hands-on exercises exploring the **Model Context Protocol (MCP)** an open standard that enables AI assistants to connect to external tools, data sources, and services in a structured, interoperable way.

## Projects

### `mcp-server-weather`

A custom MCP server written in Python that exposes real-time weather data as a tool for AI agents.

- Fetches current weather conditions from the [Open-Meteo API](https://open-meteo.com/) (free, no API key required)
- Exposes a `get_current_weather` tool that accepts latitude and longitude
- Returns temperature, humidity, wind speed/direction, precipitation, cloud cover, and more
- Built with FastMCP for minimal boilerplate

**Stack:** Python 3.13+, FastMCP, httpx, uv

---

### `gh-models-helper`

A TypeScript MCP server that lets AI agents discover and compare language models available on [GitHub Models](https://github.com/marketplace/models).

**Tools:**
- `list_available_models`: returns available model IDs with optional publisher and metadata
- `compare_models`: sends the same prompt to multiple models and returns side-by-side responses

**Resource:**
- `models://available`: a readable resource listing all available models with context window sizes and summaries

**Prompt:**
- `compare_models_prompt`: a prompt template for kicking off a multi-model comparison

Requires a `GITHUB_TOKEN` with access to GitHub Models.

**Stack:** TypeScript, Node.js, MCP SDK, axios, zod, dotenv

---

## Getting Started

### `mcp-server-weather`

**Prerequisites:** Python 3.13+, [uv](https://docs.astral.sh/uv/getting-started/installation/)

```bash
cd mcp-server-weather
uv sync
uv run python main.py
```

**Claude Desktop config:**

```json
{
  "mcpServers": {
    "weather": {
      "command": "uv",
      "args": [
        "--directory",
        "/absolute/path/to/mcp-server-weather",
        "run",
        "python",
        "main.py"
      ]
    }
  }
}
```

---

### `gh-models-helper`

**Prerequisites:** Node.js 20+, a GitHub personal access token with Models access

```bash
cd gh-models-helper
cp .env.template .env
# Add your GitHub token to .env
npm install
npm run build
npm start
```

**Claude Desktop config:**

```json
{
  "mcpServers": {
    "gh-models-helper": {
      "command": "node",
      "args": ["/absolute/path/to/gh-models-helper/dist/index.js"],
      "env": {
        "GITHUB_TOKEN": "your_token_here"
      }
    }
  }
}
```

---

## Course

**LinkedIn Learning — Model Context Protocol (MCP): Hands-On with Agentic AI**

Topics covered:
- What MCP is and why it matters for agentic AI
- MCP architecture: hosts, clients, and servers
- Building custom MCP servers in Python and TypeScript
- Exposing tools, resources, and prompts via MCP
- Connecting MCP servers to AI clients