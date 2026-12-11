# Library Scout — Pita Labs

A self-contained Google Colab notebook for reviewing open-source libraries with LangGraph, two hosted MCP servers (DeepWiki and Tavily), and LangSmith tracing.

## What it does

- Uses DeepWiki to inspect repository overview and code structure.
- Uses Tavily search to resolve bare library names and check current releases, licensing, security reports, and news.
- Builds an asynchronous LangGraph with MCP-provided tools only, MessagesState, ToolNode, tools_condition, and MemorySaver conversation memory.
- Applies Pita Labs Adopt / Try first / Avoid rules and emits concise sourced reviews.
- Includes five runnable test conversations with distinct thread IDs. The full review follow-up reuses its original thread.
- Traces runs to the LangSmith project library-scout.

## Run in Google Colab

Open library_scout.ipynb and choose Open in Colab, or open directly: https://colab.research.google.com/github/Shiral47/library-scout/blob/main/library_scout.ipynb

Run the install cell, then add these names to Colab Secrets and enable notebook access: OPENAI_API_KEY, TAVILY_API_KEY, LANGSMITH_API_KEY.

Outside Colab, the notebook falls back to environment variables with the same names. Tracing is configured for project library-scout.

The MCP connector discovers advertised tools at runtime, prints each tool name and a short redacted description, then selects targeted DeepWiki question/structure tools and Tavily search tools. Other tools, including whole-wiki dumps and crawl/extract operations, are excluded. The tool catalog can change on the MCP servers.

## Security and notebook state

Never place credentials in source, Markdown, outputs, or Git. The Tavily URL embeds its key in a query parameter; the notebook constructs it only in memory and redacts any such URL from displayed text. Keep API keys in Colab Secrets or environment variables. Notebook outputs are cleared before commit; do not save live conversation output into the notebook.

LangSmith traces contain run inputs, outputs, tool calls, and usage metadata. Do not enter private source code or confidential text into this public-repository demo. Inspect exact step timing, token counts, and cost in the library-scout project run timeline/usage metadata.

## Current MCP API

The notebook uses LangChain MCPAdapter async context-manager API from langchain[mcp]. See [LangChain MCP documentation](https://docs.langchain.com/oss/python/langchain/mcp) and [connection lifecycle](https://docs.langchain.com/oss/python/langchain/mcp/connections).
