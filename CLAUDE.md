# Talk to Your Data (MCP)

A teaching project. A CEO who doesn't write SQL asks business questions in Claude Code, and an MCP server answers them with numbers from a database. Visitors should understand MCP just by looking at this repo.

The full brief, with the story and the build stages, is in `docs/BRIEF.md`. Read it before you plan or write code.

## Rules

- **Zero cost.** No Claude API calls, API keys or paid services. Claude Code is the AI application, running on the owner's subscription.
- **Simple first.** The audience is developers and data people who are new to MCP. Choose the version that is easier to read.
- **Define every term** the first time it appears in the README or on the demo page.
- **Fictional data only.** Say clearly that the company, people and numbers are made up.
- **Never invent a number.** Numbers in the README and the demo page come from a real run.
- **Language:** code, docs and page text in English. Talk to me in Egyptian Arabic, and keep technical terms in English.

## Tech

- Python, managed with `uv`
- MCP Python SDK v1 (`mcp>=1.10,<2`) with `FastMCP`, over the stdio transport
- DuckDB for the data
- `pytest` for tests
- Demo page: plain HTML, CSS and JavaScript in `docs/`, for GitHub Pages

## Code conventions

- Every KPI is defined once, in `kpis.py`. Tools and resources both read it from there.
- The server opens the database read-only and never accepts SQL from the model.
- No tool returns names, phone numbers or emails.
- Never `print()` in the server: stdout carries the MCP messages. Log to stderr.
- Tool names, descriptions and argument types are written for Claude to read. Treat them as part of the product.

## Working together

- Build one stage at a time, and stop after each one so I can try it.
- I'm learning. Before a stage, explain the idea in a few simple sentences. After it, tell me how to check it myself.
- Run the tests before every commit. Ask me before you push.
