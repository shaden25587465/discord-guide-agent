# Discord Activities & Tutorials Guide Agent

## Project Overview

A LangGraph agent that answers questions about Discord Activities and developer tutorials using Retrieval-Augmented Generation (RAG). It can also retrieve the current date and time.

To run the project, open `Lab12_Discord_Agent.ipynb` in Google Colab, enable GPU acceleration and run all cells in order.

## 1. Chunking Method

Heading-based chunking with a chunk size of 1,500 characters and an overlap of 150 characters.

This method keeps related information together and reduces the loss of context between chunks.

A total of 365 chunks were created from 19 documentation files.

## 2. Chunk Cleaning

Before embedding, the following elements were removed:

- YAML frontmatter
- JSX imports
- HTML and JSX component tags
- Comments
- Relative link destinations

Headings, text, code blocks and tables were preserved because they contain useful information for answering questions.

## 3. Embedding Model

- Model: `nomic-embed-text`
- Dimensions: 768
- Provider: Ollama

The model converts documents and queries into vector embeddings for semantic search.

## 4. Vector Database

- Database: Chroma
- Distance metric: Cosine distance

Cosine distance measures the similarity between the query and document embeddings. A smaller distance indicates a closer match.

## 5. Sample Questions

The sample questions and relevant excerpts from the retrieved context are included in Section 7. Complete retrieval outputs are available in the notebook.

## 6. LangGraph Agent

The agent uses `qwen3:14b` through Ollama and has two main tools:

- `search_discord_docs(query)`: Searches the Discord documentation.
- `get_time(timezone)`: Returns the current date and time.

An in-memory checkpointer maintains conversation history for follow-up questions.

### Agent Graph

![LangGraph Agent](agent_graph.png)

## 7. Agent Traces

### Question 1

**My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?**

Tool: `search_discord_docs`

Argument: The question above, passed as `query`.

Retrieved context:

- Source: `activities/development-guides/networking.mdx`
- Activities in Discord are "sandboxed" via a Discord proxy.
- Requests to external URLs may fail with a `blocked:csp` error.
- The Embedded App SDK provides the `patchUrlMappings` API.

Answer:

Discord uses a proxy to sandbox Activities for security purposes. External API requests may therefore be blocked by CSP.

Configure URL mappings in the Discord Developer Portal and use the mapped URL when making requests. The `patchUrlMappings` API can also be used when external libraries make requests to unmapped URLs.

### Question 2

**What is the Gateway Close Event code for Invalid Shard, and can you reconnect?**

Tool: `search_discord_docs`

Argument: The question above, passed as `query`.

Retrieved context:

Source: `topics/opcodes-and-status-codes.mdx`

| Code | Description | Explanation | Reconnect |
|---|---|---|---|
| 4010 | Invalid shard | You sent us an invalid shard when identifying. | false |

Answer:

The Gateway Close Event code for Invalid Shard is **4010**. Reconnection is not allowed.

### Question 3

**What's today's date?**

Tool: `get_time`

Argument: `{"timezone": "UTC"}`

Tool output:

`2026-12-10 15:20:32 UTC`

Answer:

December 10, 2026.

No documents were retrieved.

### Question 4 — Turn 1

**What are Linked Roles in Discord?**

Tool: `search_discord_docs`

Argument: `{"query": "What are Linked Roles in Discord?"}`

Retrieved context:

Source: `tutorials/configuring-app-metadata-for-linked-roles.mdx`

Linked roles require users to connect to third-party services and meet defined criteria. Apps must also set up an OAuth2 flow with the `role_connections.write` scope.

Answer:

Linked Roles are Discord roles that users can obtain by connecting their accounts to third-party services and meeting specific criteria.

### Question 4 — Turn 2

**Give me the .env variables needed for that tutorial, with a comment header containing today's date.**

Tools and arguments:

- `search_discord_docs`: `{"query": "Linked Roles tutorial: Give me the .env variables needed for that tutorial, with a comment header containing today's date."}`
- `get_time`: `{"timezone": "UTC"}`

Retrieved context:

Source: `tutorials/configuring-app-metadata-for-linked-roles.mdx`

The configuration section contains five environment variables. It also explains how to generate a cookie secret using `crypto.randomUUID()`.

Time tool output: `2026-12-10 15:20:51 UTC`

Answer:

```env
# 2026-12-10
DISCORD_CLIENT_ID=<your-value>
DISCORD_CLIENT_SECRET=<your-value>
DISCORD_TOKEN=<your-value>
DISCORD_REDIRECT_URI=https://<your-app-domain>/discord-oauth-callback
COOKIE_SECRET=<random-generated-UUID>
```

Both turns use the same conversation thread.

### Question 5

**Hi, what can you help me with?**

Tools: None.

Arguments: None.

Retrieved context: None.

Answer:

I can help with Discord developer questions, Activities, the Discord API, tutorials and current date and time queries.

## Bonus

### Bonus 1 — Multimodal Embeddings

CLIP ViT-B/32 was used to generate image embeddings. A total of 43 referenced documentation images were stored in Chroma using cosine distance.

An image search for the Linked Roles consent dialog successfully retrieved `images/tutorials/linked-roles-consent-dialog.png`.

### Bonus 2 — FastAPI Application

A FastAPI application was implemented with a `/ask` endpoint.

Example request:

```json
{
  "message": "What are Linked Roles in Discord?"
}
```

The application was tested successfully and returned HTTP status code `200`.

### Bonus 3 — Live Public API

The `get_discord_status` tool retrieves the current Discord service status using:

https://discordstatus.com/api/v2/status.json

**Question:** Is Discord having any outage right now?

**Tool:** `get_discord_status`

**Arguments:** `{}`

**Answer during testing:** All Systems Operational.
