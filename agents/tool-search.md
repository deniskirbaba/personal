# Tool search, progressive disclosure and function calling

> Where is my order #314?

A store’s support agent might need just one function, `get_order`, to answer this question. If the application loads all 100 of the store’s functions up front, the model also receives the schemas for starting a return and sending an SMS before it makes a single call. **How can the agent access the entire catalog and still leave room in the context window for the conversation?**

## How much context do tools take up?

With [function calling](https://developers.openai.com/api/docs/guides/function-calling), the application passes function definitions in the `tools` array. By default, the model receives the function names, descriptions and JSON schemas that specify parameter types and constraints. All of these count toward the input token budget.

Here are the first ten functions in the store’s catalog.

```text
get_order()
create_order()
cancel_order()
get_customer()
update_customer()
create_return()
check_return_eligibility()
send_email()
send_sms()
get_delivery_status()
```

Suppose a full function definition takes 300 tokens on average. The entire catalog would take **100 × 300 = 30,000 tokens**. This is an illustrative estimate. The actual count depends on the descriptions, schemas and tokenizer.

## Progressive disclosure

**Progressive disclosure** means giving the model details as it needs them for the next step.

Suppose the application maintains its own tool registry. At the start of the conversation, it gives the model three tool definitions.

| Tool | Why make it available up front? |
| --- | --- |
| `get_order` | Check an order’s status |
| `get_customer` | Look up customer details |
| `tool_search` | Find other functions using a description of the task |

The first two functions belong to the store’s catalog of 100. The other 98 stay in the registry for now. The application adds `tool_search` as a separate utility. At 300 tokens per definition, the initial cost is **3 × 300 = 900 tokens**. If the agent needs to search, the search itself and the schemas it retrieves will use additional tokens.

[Agent skills](skills.md#progressive-disclosure) and [MCP tool discovery](mcp.md#progressive-tool-discovery) follow a similar pattern.

## How the agent checks return eligibility

### 1. The customer asks a question

> Can I return item #567 from order #314?

### 2. The model checks the available tools

In this example, neither `get_order` nor `get_customer` checks the store’s return policy. The application also provides a custom search function. Here is its definition in `tools`.

```json
{
  "type": "function",
  "name": "tool_search",
  "description": "Find available functions using a description of the task",
  "parameters": {
    "type": "object",
    "properties": {
      "query": { "type": "string" }
    },
    "required": ["query"],
    "additionalProperties": false
  }
}
```

### 3. The model requests a search

The model can describe the task without knowing the function’s name. It passes the following arguments to `tool_search`.

```json
{
  "query": "Check whether an item is eligible for return"
}
```

### 4. The application searches the registry

The backend ranks the store’s 100 functions. The table shows illustrative relevance scores for five candidates.

| Function | Relevance |
| --- | ---: |
| `check_return_eligibility` | 98% |
| `get_order_return_context` | 94% |
| `create_return` | 85% |
| `cancel_order` | 42% |
| `send_email` | 3% |

Search options include keyword matching, BM25, embedding search in a vector database and category filters. A hybrid approach can combine BM25 with vector search.

### 5. The application adds the matching schema to the model’s context

The top result is enough to answer this question. The application returns the search result to the model and includes the full function definition in the `tools` array of the next request.

```json
{
  "type": "function",
  "name": "check_return_eligibility",
  "description": "Check whether an item is eligible for return without starting a return",
  "parameters": {
    "type": "object",
    "properties": {
      "order_id": { "type": "integer" },
      "product_id": { "type": "integer" }
    },
    "required": ["order_id", "product_id"],
    "additionalProperties": false
  }
}
```

### 6. The model requests a call to the selected function

The model extracts both IDs from the customer’s question and uses them as arguments to `check_return_eligibility`.

```json
{
  "order_id": 314,
  "product_id": 567
}
```

### 7. The backend checks eligibility

The application runs the function and sends the result to the model.

```json
{
  "eligible": true,
  "days_remaining": 7
}
```

### 8. The model answers the customer

> Yes, you can return item #567 from order #314. You have 7 days left to return it.

**The agent hasn’t started a return.** The customer only asked about eligibility, so the check was enough. The `create_return` function stayed in the registry.

## When to search for a tool

```mermaid
flowchart TD
    U["Customer question"] --> M{"Does the model already have the function schema?"}
    M -->|Yes| F["Model requests a function call with arguments"]
    M -->|No| S["Model requests a tool search"]
    S --> R["Application searches the catalog of 100 functions"]
    R --> H{"Did the search find a match?"}
    H -->|Yes| L["Application sends the schema to the model"]
    L --> F
    H -->|No| Q["Agent asks for clarification or explains the limitation"]
    F --> B["Backend runs the function"]
    B --> A["Model receives the result and answers the customer"]
```

For an order status question, the agent can request `get_order` immediately. Checking return eligibility takes an extra search step. Keeping frequently used functions available up front saves that step on common requests.

## How tool search resembles RAG

Both tool search and retrieval-augmented generation (RAG) select a small subset of a larger collection for the current request.

| Question | RAG | Tool search |
| --- | --- | --- |
| What do we store? | Documents and chunks | Function descriptions and schemas |
| Where do we store it? | Knowledge base | Tool registry |
| What do we look for? | Information relevant to the question | A tool for the task |
| What enters the model’s context? | Document excerpts | Function definitions |
| What does the model gain? | Facts to support an answer | The ability to request a function call |

RAG can retrieve the store’s standard return window from its policy. Tool search can find a function that checks the deadline for a specific item in a specific order. A vector database is optional for tool search.

## Tool search in the OpenAI Responses API

The Responses API supports built-in `tool_search` starting with GPT-5.4. In the store example, `tool_search` was the **name of a custom function**. The model used function calling twice, first to search and then to check return eligibility. In the Responses API, `"type": "tool_search"` specifies a **built-in tool type**.

### Hosted tool search

If you know which tools are available when you send the request, you can let OpenAI handle the search. This request excerpt shows a single deferred function.

```json
{
  "tools": [
    {
      "type": "tool_search"
    },
    {
      "type": "function",
      "name": "check_return_eligibility",
      "description": "Check whether an item is eligible for return without starting a return",
      "defer_loading": true,
      "parameters": {
        "type": "object",
        "properties": {
          "order_id": { "type": "integer" },
          "product_id": { "type": "integer" }
        },
        "required": ["order_id", "product_id"],
        "additionalProperties": false
      }
    }
  ]
}
```

**The application can send all 100 definitions to the API while the model loads full schemas only as needed.** What the model sees before a search depends on how you group the functions.

| What the application passes in `tools` | What the model sees before a search |
| --- | --- |
| An individual function with `defer_loading: true` | The function’s name and description. The parameter schema loads later |
| A `namespace` with all functions deferred | The namespace’s name and description. Individual function definitions load later |

Within a `namespace`, set `defer_loading` on each function you want to defer. A namespace can contain both immediately available and deferred functions. The 900-token estimate from the custom registry example therefore doesn’t carry over directly to built-in search.

### Who runs the search?

| Mode | How it works |
| --- | --- |
| Hosted tool search | OpenAI searches the declared tools and loads the matching definitions in a single API response |
| Client-executed tool search | With `"execution": "client"`, the model returns a `tool_search_call`. The application searches its own registry and returns matching definitions in a `tool_search_output` with the same `call_id` |

Even when OpenAI handles the search, the application still runs the store’s `check_return_eligibility` function at the model’s request.

See [OpenAI’s guide to tool search](https://developers.openai.com/api/docs/guides/tools-tool-search) for details.

## How the three concepts fit together

| Concept | Role | Return example |
| --- | --- | --- |
| **Progressive disclosure** | Provide details as needed | Load the eligibility schema only when a customer asks about a return |
| **Tool search** | Find and load a relevant tool | Find `check_return_eligibility` from the task description |
| **Function calling** | Request a call to a specific function | Pass `order_id=314` and `product_id=567` as arguments |
