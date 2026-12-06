# Demo MCP Server (`mcpserverdemo`)

A lightweight Model Context Protocol (MCP) server built with Python that exposes arithmetic tools to MCP-compatible AI clients such as Claude Desktop and VS Code Copilot.

## Available Tools

* **`add(a: int, b: int) -> int`**: Adds two integers and returns their sum.

---

## Prerequisites

* Python 3.10 or higher
* [`uv`](https://astral.sh) (recommended for running directly from GitHub without manual installation)

---

## Quick Start (Claude Desktop)

Add the following configuration to your `claude_desktop_config.json` file:

* **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
* **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

### Standard Setup (macOS, Linux, and Windows)

```json
{
  "mcpServers": {
    "demo-server": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/Maverick-77421/mcpserverdemo.git",
        "mcp-server"
      ]
    }
  }
}
```

### Windows Smart App Control Workaround

If Windows Smart App Control blocks unsigned `.exe` wrappers or temporary `uv` shims (`os error 4551`), install the package into your signed Python environment (such as official Python from python.org or Anaconda) and run it as a module:

1. **Install from GitHub:**
   ```powershell
   pip install git+https://github.com
   ```

2. **Add to `claude_desktop_config.json`:**
   ```json
   {
     "mcpServers": {
       "demo-server": {
         "command": "python",
         "args": [
           "-m",
           "mcpserver.__main__"
         ]
       }
     }
   }
   ```
   *(Replace `"python"` with the full path to your signed Python executable if needed, e.g., `C:\\Users\\<username>\\anaconda3\\python.exe`.)*

---

## Example Usage

Once connected to Claude Desktop or VS Code Copilot, try asking:

> *"Use the add tool to calculate 125 + 375."*
