---
name: mcp-connector
description: Design, configure, debug, and integrate Model Context Protocol (MCP) servers and tools safely. Use when connecting AI agents to external APIs, databases, or internal services via MCP.
---

# MCP Connector

## Workflow
1. Define minimal, well-typed tool schemas with crisp descriptions, parameter constraints, and read vs. write boundaries.
2. Choose transport (stdio for local CLI servers, Streamable HTTP/SSE for remote services) and configure auth cleanly.
3. Validate inputs, return structured errors with actionable hints, and avoid leaking credentials in tool outputs.
4. Test discovery, invocation, error handling, and timeouts end-to-end before registering in `mcp_config.json`.
