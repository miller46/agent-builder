# 10 - Model Context Protocol (MCP)

MCP is a universal adapter standard for connecting LLMs to external tools and data sources. If individual tool integrations are wrenches (each shaped for one bolt), MCP is a power outlet — a standardized interface that anything can plug into.

**How it works:**
1. An MCP server exposes a set of available tools with their schemas
2. The LLM queries the MCP server to discover what tools are available
3. The LLM makes structured calls to invoke specific tools through the server
4. The server executes and returns results

The value is interoperability. Instead of building custom integrations for every tool-model combination, tool providers implement the MCP server spec once, and any MCP-compatible model can use their tools.

**When to use it:** When you want to connect an LLM to a growing ecosystem of tools without building bespoke integrations for each one. Especially valuable when you want to swap models or add tools without rewriting your orchestration layer.

**Key consideration:** MCP adds an abstraction layer. For simple, static tool setups, direct function calling may be simpler. MCP pays off when you need flexibility and interoperability across multiple tools and models.
