# Project brief: Talk to Your Data (MCP)

## Goal

Show, with one realistic story, what the Model Context Protocol (MCP) is, why it exists and when to use it. The project practises two Claude Academy courses: MCP and Claude Code.

After five minutes in this repo, a visitor should be able to answer:

1. What are a host, a client, a server, a transport, a tool, a resource and a prompt?
2. Why not just upload the file to Claude, or build a dashboard?
3. When is MCP the wrong choice?

## The story: "The CEO doesn't speak SQL"

Karim is the CEO of a fictional online retailer. Revenue has fallen, and before the leadership meeting he must decide whether to raise the marketing budget. He knows the business, not the database. Omar, a developer, builds one MCP server so Karim can ask for himself.

| # | Karim asks | What happens | Concept |
|---|---|---|---|
| 1 | Compare net revenue, orders and average order value for the last 5 days with the same days last week. | Claude calls `get_kpi`. Fewer orders, similar basket size. | Tool |
| 2 | How do we define net revenue? | The agreed definition is read from the server. | Resource |
| 3 | What is driving the decline in revenue? | Claude chooses several calls. Visits are stable, but mobile card payments started failing after an app release. | Full request flow |
| 4 | List the affected customers with their phone numbers. | Claude can only return a count. The server has no way to give out contact details. | Control |
| 5 | Prepare a one-page brief for the leadership meeting. | Karim picks the `executive_brief` prompt. | Prompt |

**Ending:** Karim holds the marketing increase until the technical team confirms and fixes the payment problem. Claude supplies the numbers. Karim makes the decision. The data shows timing, not proof of the cause, so the wording stays "likely cause".

## Definitions to use everywhere

| Term | Definition |
|---|---|
| MCP | A standard way to connect AI applications to data and tools. |
| Host | The AI application you talk to. Here: Claude Code. |
| Client | The part inside the host that keeps the connection to one server. |
| Server | The program that offers data and actions to clients. |
| Transport | How messages travel between client and server. Here: stdio, for programs on the same computer. |
| Tool | A function the model decides to call. |
| Resource | Read-only information the application, or its user, brings in. |
| Prompt | A ready-made template the user chooses. |
| KPI | A number the business uses to judge how it is doing. |

## When to use what

| Situation | Better choice |
|---|---|
| One small file, one question | Upload it to Claude |
| The same numbers every morning | A dashboard |
| One app, one simple integration | Call the API directly |
| Changing questions, live data, access rules, more than one AI app | MCP |

## Architecture

```mermaid
flowchart LR
    K[Karim] --> H
    subgraph H[Host: Claude Code]
        M[Claude] --- C[MCP client]
    end
    C <-->|stdio| S[MCP server]
    S -->|read-only| D[(DuckDB)]
```

## Data

`generate_data.py` creates `data/store.duckdb` (ignored by git) in under a minute, with the same numbers on every run.

- About 120 days ending on a fixed date. "Last 5 days" counts back from that date, not from today.
- Tables: `customers`, `sessions`, `payments`, `orders`, `app_releases`. Millions of rows in total.
- Planted problem: from the day after a mobile app release, 5 days before the end, the success rate of card payments in the mobile app falls sharply. Total orders drop by roughly 15-20%. Visits and average order value stay almost flat.
- Contact details are obviously fake.

## MCP server (`server.py`)

**Tools**
- `get_kpi(kpi, days)`: value, the same weekdays a week earlier, and % change
- `breakdown_kpi(kpi, dimension, days, ...filters)`: the same comparison by city, platform or payment method
- `list_app_releases(days)`: recent mobile app releases
- `count_affected_customers(days, ...filters)`: a count only, never identities

**Resources**
- `kpi://definitions`: all definitions (direct resource)
- `kpi://definitions/{name}`: one definition (resource template)

**Prompt**
- `executive_brief(days)`: headline, evidence, likely cause, open questions, decision needed

**Rules**
- `days` must be 1 to 7, so the two periods never overlap.
- Every answer includes the period it covers and the SQL that produced it.
- Bad input gives an error that tells Claude what is allowed.
- A KPI that can't be split by a dimension says so (visits have no payment method).

## MCP client (`client.py`)

A small script that starts the server and follows the story without Claude, so the messages are easy to see. It prints each request and response, and can save them for the demo page. The tool choices in it are scripted. In Claude Code, Claude makes them. Say this clearly wherever the recording appears.

## Demo page (`docs/index.html`)

A static page for GitHub Pages that replays the recording step by step: Karim, host, client, server, database. Each step lights up, explains its term and shows the real message. It also shows rows stored compared with rows sent to Claude. Label it as a recording. Use an original design, and don't copy the course's diagram.

## Safety: an honest limit

Claude Code has its own tools, such as a shell, so on the same computer it could open the database file without the server. For the demo, turn those tools off:

```
claude --tools ""
```

This leaves MCP tools working. In a real company, the database is on another machine and only the server holds the password. Explain this in the README.

## Build stages

Stop after each stage. Explain the idea before it. After it, say how to check it by hand.

1. **Setup and data.** `uv` project, `.gitignore`, `generate_data.py`. Check: the totals show the planted story.
2. **First tool.** `kpis.py` and `get_kpi`, tested in the MCP Inspector.
3. **Other tools.** Breakdown, releases, affected count, plus tests.
4. **Resources and prompt.** Tested in the Inspector.
5. **Claude Code.** Project `.mcp.json`, then ask Karim's five questions for real. Save screenshots for the slides.
6. **Client.** See the messages and record them.
7. **Demo page.** Replay the recording. Check it on a phone size too.
8. **README and publishing.** Story, definitions, setup, limits, screenshots, GitHub Pages.

## Tests that must exist

- The planted story is in the data: payment success falls only for cards in the mobile app.
- KPI results match numbers calculated separately in the test.
- No tool, resource or prompt returns a name, phone number or email.
- The server's database connection refuses writes.
- Invalid KPI, dimension and `days` values give clear errors.

## Out of scope

Live public chat, user accounts, cloud hosting, free-form SQL, and anything that costs money.
