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

### Prompts, Resources и Tools на примере календаря

| Возможность MCP | Кто и как её использует | Пример с календарём |
| --- | --- | --- |
| **Prompts** · `prompts/get` | **Пользователь** выбирает шаблон запроса и указывает параметры | «Назначь встречу с командой на {N} минут» |
| **Resources** · `resources/read` | **Приложение** читает данные для контекста модели | Расписание участников на выбранный день |
| **Tools** · `tools/call` | **Модель** выбирает функцию и аргументы | `schedule_event` подбирает время и создаёт встречу |

Если пользователь выбрал 30 минут, `prompts/get` вернёт запрос с этой длительностью. Чтение расписания через `resources/read` оставит календарь без изменений. Встречу создаст `schedule_event` — инструмент конкретного сервера календаря, который клиент вызывает через `tools/call`.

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

## Что попадает в контекст модели?

**Host решает, какие из доступных приложению данных передать модели.**

### Как ответ MCP-сервера попадает в контекст?

Приложение может обработать ответ перед передачей модели. Обычно MCP client — это компонент внутри host. Он отвечает за протокол обмена.

Результат вызова инструмента может пройти такой путь.

```text
MCP server возвращает результат
    ↓
MCP client принимает и разбирает протокольное сообщение
    ↓
Host получает результат и подготавливает его для модели
    ↓
Host добавляет результат инструмента в следующий запрос к LLM
    ↓
Модель читает результат и продолжает работу
```

Например, сервер вернул 1 000 записей. Host может передать модели всё, выбрать нужные поля или предварительно отфильтровать записи. Для [resources](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts#resources) документация прямо оставляет этот выбор приложению.

В случае с трекером задач следующий запрос к модели мог бы выглядеть так.

```text
User: Какой статус задачи ABC-123?
Assistant tool call: get_issue({"id": "ABC-123"})
Tool result: {"status": "In Progress", "assignee": "Alex"}
```

Получив этот контекст, модель может сообщить, что задача в работе и за неё отвечает Alex.

### Что попадает в контекст после получения списка tools?

Чтобы вызвать инструмент, модели обычно нужны три поля.

| Поле | Зачем модели |
|---|---|
| `name` | Указать, какой инструмент вызвать |
| `description` | Понять, когда и зачем его использовать |
| `inputSchema` | Сформировать корректные аргументы |

Поле `title` предназначено прежде всего для человека. Даже зная `name` и `title`, модель может ошибиться с параметрами вызова. Host адаптирует [описания инструментов](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture#understanding-the-tool-discovery-response) к интерфейсу конкретной модели.

### Progressive tool discovery

Если серверов десятки, а инструментов сотни, их полные описания могут занять большую часть контекстного окна. Приложение может подгружать описания по запросу.

1. Host хранит каталог инструментов у себя.
2. Host предоставляет модели небольшой инструмент поиска, например `search_tools`.
3. Модель ищет нужную возможность.
4. Host передаёт ей полное описание выбранных инструментов.

Host может передать модели весь каталог сразу. Для больших каталогов в документации рекомендуют [progressive tool discovery](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices#progressive-tool-discovery).

В [примере с интернет-магазином](tool-search.md) агент находит среди 100 функций одну для проверки возврата. Там же разобрано, как связаны Tool Search, Progressive Disclosure и Function Calling.

> MCP стандартизирует обмен между client и server. Host управляет тем, какие определения инструментов и результаты их выполнения попадут в контекст LLM, в каком виде и в какой момент.

## Как настроить MCP в Codex

Глобальные подключения задаются в `~/.codex/config.toml`, проектные — в `<project>/.codex/config.toml`.

Codex учитывает конфиги по пути от корня проекта до рабочей папки. Например, если в корне задан сервер `project_docs`, а в `backend/.codex/config.toml` — `backend_tools`, при запуске из `backend/` будут доступны оба подключения и глобальные серверы. При совпадении ключей приоритет имеет ближайший конфиг.

Для подключения удалённого сервера укажите его URL.

```toml
[mcp_servers.project_docs]
url = "https://docs.example.com/mcp"
```

Чтобы отключить унаследованный сервер в проекте, можно задать `enabled = false`.

```toml
[mcp_servers.some_global_server]
enabled = false
```

Для локального сервера задаются команда запуска и аргументы.

```toml
[mcp_servers.local_helper]
command = "python3"
args = ["/absolute/path/to/mcp_server.py"]
```
