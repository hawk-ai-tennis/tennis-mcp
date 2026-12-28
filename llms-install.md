# Installing the Hawk-AI Tennis MCP server

Hawk-AI is a hosted (remote) MCP server over Streamable HTTP. There is nothing to clone, build or run locally.

URL: `https://mcp.hawk-ai.io` (connectors in an app) or `https://mcp.hawk-ai.io/mcp` (command line and other MCP clients). Same server.

The person signs in with their email address, in their browser, the first time the server is used. It is free. Do not ask them for any credentials.

## Claude Code

```bash
claude mcp add --transport http --scope user hawk-ai https://mcp.hawk-ai.io/mcp
```

Then run `/mcp`, pick `hawk-ai` and sign in.

## Claude (web, desktop, mobile)

Settings, Connectors, Add custom connector, paste `https://mcp.hawk-ai.io` and sign in. The person does this in the app.

## ChatGPT

Settings, Connectors, add a custom connector, paste `https://mcp.hawk-ai.io` and sign in.

## Codex

```bash
codex mcp add hawk-ai --url https://mcp.hawk-ai.io/mcp
codex mcp login hawk-ai
```

## Antigravity

```bash
agy mcp add --type http hawk-ai https://mcp.hawk-ai.io/mcp
```

Then type `/mcp`, pick `hawk-ai` and choose Authenticate.

## Check it works

Call `elo_rankings` with no arguments. It returns the current top 20 and confirms the connection. If it fails with an authentication error, tell the person to sign in again.

## Using it

- Call `get_guide(tour)` once per tour before any `run_sql` or `run_multiple_sql`. It returns the schema and the counting rules.
- `tour` is `"atp"` (default) or `"wta"`. They are two separate databases.
- The computed tools (`match_preview`, `win_probability`, `elo_rankings`, `simulate_tournament`, `pressure_profile`, `weather_profile`, `notable_facts`, `rating_chart`, `upcoming_matches`) need no guide.
- Limits: read-only SQL, 60 queries per minute, 500 rows per query, 40 seconds per query, and a daily volume budget per account that normal use never reaches.

## When a call is refused

| You see | It means | Do |
|---------|----------|----|
| Authentication required | The sign-in expired | Sign in again from your assistant |
| Rate limit reached | More than 60 calls in a minute | Retry after the delay given |
| Query timeout | The query ran over 40 seconds | Narrow it: one season, one player, one tournament level |
| Table not allowed | The query reads a table outside the guide | Use the tables listed by `get_guide` |
| Daily data allowance reached | The account pulled an unusual volume today: SQL answers are shortened, then paused | Computed tools still work. It resets at 00:00 UTC |
