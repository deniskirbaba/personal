# Model Context Protocol (MCP)

Notes on the 2026-07-28 version of the protocol, based on the [introduction](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) and [architecture guide](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture).

MCP is an open standard for connecting AI applications such as Claude Code and Codex to external data sources, tools and workflows. A useful analogy is a USB-C port for AI applications.

## Host, client and server

- **Host** — the AI application. It creates a separate MCP client for each server it connects to.
- **Client** — a component that maintains a connection with one server and obtains context for the host.
- **Server** — a program that provides context and capabilities to clients. A local server using stdio typically serves one client. A remote server using Streamable HTTP can serve many clients.

## Data layer

MCP defines the structure and meaning of messages between clients and servers. It uses JSON-RPC 2.0 for requests, responses and notifications.

In this version, MCP is **stateless**. Each request carries the protocol version and relevant capabilities in its `_meta` field so the server can process the request independently. Clients should also identify themselves there unless configured otherwise. Servers advertise supported versions and capabilities through `server/discover`, a method servers must support and clients can call before other requests.

### Server primitives

| Primitive | Purpose | Example for a database server |
| --- | --- | --- |
| Tools | Functions the application can call | Query a table |
| Resources | Data the application can read | Database schema |
| Prompts | Reusable templates for model interactions | Few-shot examples for writing queries |

Clients use `*/list` methods to discover primitives. For example, a client can call `prompts/get` to retrieve a prompt, or `tools/list` followed by `tools/call` to discover and execute a tool.

### Prompts, resources and tools in a calendar app

| MCP primitive | Who uses it and how | Calendar example |
| --- | --- | --- |
| **Prompts** · `prompts/get` | The **user** chooses a prompt template and supplies the arguments | “Schedule a {N}-minute meeting with the team” |
| **Resources** · `resources/read` | The **application** reads data for the model’s context | Participants’ schedules for the selected day |
| **Tools** · `tools/call` | The **model** chooses a function and its arguments | `schedule_event` finds a time and creates the meeting |

If the user chooses 30 minutes, `prompts/get` returns a prompt with that duration filled in. Reading schedules with `resources/read` leaves the calendar unchanged. To create the meeting, the client uses `tools/call` to invoke `schedule_event`, a tool provided by this calendar server.

### Notifications

A JSON-RPC notification requires no response. For example, when a server adds a tool, it can notify clients that the list of available tools has changed.

## Tool discovery

The host connects to configured servers, discovers their capabilities and maintains a tool catalog. A `tools/list` response describes each tool with fields including the following.

- `name` — a unique identifier within the server’s namespace, such as `calculator_arithmetic`.
- `title` — a human-readable display name.
- `description` — what the tool does and when to use it.
- `inputSchema` — the JSON Schema for input parameters.

Here is pseudocode for collecting tools from multiple servers.

```python
# Pseudo-code using MCP Python SDK patterns
available_tools = []
for client in app.mcp_clients():
    tools_response = await client.list_tools()
    available_tools.extend(tools_response.tools)
conversation.register_available_tools(available_tools)
```

## What goes into the model’s context?

**The host decides what data the application shares with the model.**

### How does an MCP server response reach the model?

The application can process the response before passing it to the model. The MCP client usually runs inside the host and handles protocol messages.

A tool result might follow this path.

```text
The MCP server returns a result
    ↓
The MCP client receives and parses the message
    ↓
The host receives the result and prepares it for the model
    ↓
The host includes the tool result in the next request to the LLM
    ↓
The model reads the result and continues the task
```

Suppose the server returns 1,000 records. The host can pass every record to the model, select specific fields or filter the records first. The MCP documentation for [resources](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts#resources) explicitly leaves this choice to the application.

For an issue tracker, the next request to the model might look like this.

```text
User: What’s the status of issue ABC-123?
Assistant tool call: get_issue({"id": "ABC-123"})
Tool result: {"status": "In Progress", "assignee": "Alex"}
```

With that context, the model can tell the user that the issue is in progress and assigned to Alex.

### What does the model see after tool discovery?

The model typically needs three fields to call a tool.

| Field | How the model uses it |
|---|---|
| `name` | Identify which tool to call |
| `description` | Decide when and why to use it |
| `inputSchema` | Supply valid arguments |

The `title` field is primarily for people. Even with both `name` and `title`, the model may get the arguments wrong. The host adapts [tool definitions](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#understanding-the-tool-discovery-response) to the interface of the model it uses.

### Progressive tool discovery

With dozens of servers and hundreds of tools, full tool definitions can take up most of the context window. The application can load definitions on demand.

1. The host maintains a tool catalog.
2. The host gives the model a lightweight search tool such as `search_tools`.
3. The model searches for the capability it needs.
4. The host sends the model the full definitions of the selected tools.

The host can also send the whole catalog up front. For large catalogs, the MCP documentation recommends [progressive tool discovery](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices#progressive-tool-discovery).

In the [online store example](tool-search.md), an agent searches a catalog of 100 functions to find one that checks whether an item is eligible for return. The example shows how tool search, progressive disclosure and function calling work together.

> MCP standardizes communication between the client and the server. The host decides which tool definitions and results to add to the model’s context, when to add them and how to format them.

## Configuring MCP in Codex

Define global connections in `~/.codex/config.toml` and project connections in `<project>/.codex/config.toml`.

Codex reads configuration files along the path from the project root to the working directory. Suppose the root configuration defines `project_docs` and `backend/.codex/config.toml` defines `backend_tools`. Starting Codex from `backend/` gives you access to both servers and any global servers. If multiple files define the same key, the one closest to the working directory takes precedence.

To connect to a remote server, specify its URL.

```toml
[mcp_servers.project_docs]
url = "https://docs.example.com/mcp"
```

To disable an inherited server for this project, set `enabled = false`.

```toml
[mcp_servers.some_global_server]
enabled = false
```

For a local server, specify the command and arguments to start it.

```toml
[mcp_servers.local_helper]
command = "python3"
args = ["/absolute/path/to/mcp_server.py"]
```
