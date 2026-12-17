# Model Context Protocol (MCP) Demo

A concise Python notebook demonstrating how to build an **MCP Server**, expose a typed Python function as an MCP tool, and invoke it programmatically using an **MCP Client**.

## Key Features & Workflow

1. **MCP Server Setup**: Initializes an `MCPServer` instance (`"Colab MCP Demo"`) using the `mcp` Python SDK.
2. **Tool Registration**: Exposes a typed Python function (`add_numbers(a: int, b: int) -> int`) as an MCP tool via `@server.tool()`.
3. **Client Discovery & Execution**: Connects an async `mcp.Client` directly to the in-notebook server, lists available tools (`client.list_tools()`), and invokes `add_numbers` (`client.call_tool(...)`) to inspect structured output.

## Tech Stack

- **Python 3** (with `async`/`await`)
- **Model Context Protocol Python SDK (`mcp>=2,<3`)** (`MCPServer`, `Client`)
- **Google Colab / Jupyter Notebook**

## Getting Started

1. Open `model_context_protocal.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Install the MCP SDK (handled in the first cell):
   ```bash
   pip install "mcp>=2,<3"
   ```
3. Run all cells sequentially to start the server, discover tools, and execute the sample tool call.

## Project Structure

```text
MCP/
├── model_context_protocal.ipynb   # Minimal MCP server and client demo notebook
└── README.md                      # Project documentation
```
