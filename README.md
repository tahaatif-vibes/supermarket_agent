# Campus Mart Assistant

HCCDA-AI Final Lab 2

- **Name:** Muhammad Taha
- **Roll number:** 1234
- **Class:** HCCDA-AI 

## What it does

A customer assistant for Campus Mart, a supermarket. It uses two tools and an agent that picks the right one:

| Question type | Tool | Source |
|---|---|---|
| Store rules (hours, returns, refunds, delivery, payment, loyalty, damaged items) | `search_policy` | RAG over `data/store_policy.txt` |
| Stock and price | `check_stock` | MCP server `stock_server.py` |
| Two-part question | both tools | |
| Anything else | no tool | Replies: `I don't know. Please ask at the customer counter.` |

## Files

- `agent.py`: RAG tool, agent and the 5 test questions
- `stock_server.py`: MCP server with the `check_stock` tool
- `data/store_policy.txt`: store policy used for RAG
- `screenshots/`: output of the 5 test questions

## How to run

1. Install the packages:
   ```
   pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-ollama langchain-google-genai
   ```
2. Pull the models:
   ```
   ollama pull nomic-embed-text
   ollama pull qwen3.5:4b
   ```
3. From inside this folder, run:
   ```
   python agent.py
   ```

## How it works

1. The policy file is split into 300-character chunks with 50 characters of overlap, embedded, and stored in an in-memory vector store.
2. `search_policy` returns the 3 most similar chunks.
3. `check_stock` looks up a product in a small stock table and returns size, availability, quantity and price in Rs.
4. The agent gets both tools and a system prompt that tells it which tool to use, to answer only from tool results, and to say it does not know otherwise.

## Screenshots

See the `screenshots/` folder for the answers to all 5 questions.
