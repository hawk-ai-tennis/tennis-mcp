<div align="center">

<img src="assets/logo.png" alt="Hawk-AI logo" width="96">

# Hawk-AI Tennis MCP

**Ask your AI anything about tennis.**

660,000+ ATP, WTA and Challenger matches since 1968, inside Claude, ChatGPT, Gemini and the rest.<br>
Your AI answers with real data and makes nothing up.

![Free](https://img.shields.io/badge/-Free-B94A21?style=flat-square)
![ATP + WTA + Challenger](https://img.shields.io/badge/-ATP_%2B_WTA_%2B_Challenger-3B2A22?style=flat-square)
![Updated daily](https://img.shields.io/badge/-Updated_daily-B94A21?style=flat-square)
![Since 1968](https://img.shields.io/badge/-Since_1968-3B2A22?style=flat-square)

[Connect](#connect) · [What you can do](#what-you-can-do) · [Data](#in-the-database) · [Tools](#tools) · [Website](https://hawk-ai.io)

</div>

## Connect

```
https://mcp.hawk-ai.io
```

**Claude** and **ChatGPT**: open Settings → Connectors → Add custom connector, paste the URL, then sign in with your email address. It's free.

<details>
<summary><b>Codex</b></summary>

```bash
codex mcp add hawk-ai --url https://mcp.hawk-ai.io/mcp
codex mcp login hawk-ai
```

</details>

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http --scope user hawk-ai https://mcp.hawk-ai.io/mcp
```

Then type `/mcp`, pick hawk-ai and sign in.

</details>

<details>
<summary><b>Antigravity</b></summary>

```bash
agy mcp add --type http hawk-ai https://mcp.hawk-ai.io/mcp
```

Then type `/mcp`, pick hawk-ai, then Authenticate.

</details>

<details>
<summary><b>Other MCP client</b></summary>

Add a remote MCP server, HTTP transport, with this address, then sign in:

```
https://mcp.hawk-ai.io/mcp
```

</details>

## What you can do

- **Look up any result**: matches, scores, titles, head-to-heads, from 1968 to this week.
- **Compare players**: by surface, season, tournament level or opponent ranking.
- **Dig into the stats**: serve, return, break points, tie-breaks, deciding sets.
- **Find records and streaks**: the kind of question no website has a page for.
- **Prepare a match**: form, head-to-head, fatigue, win probability, odds.
- **Simulate a draw**: title chances for every player.
- **See it as a chart**: Elo or ranking over time.

Ask in your own words, in your own language. Your AI queries the database itself.

For betting: 18+. Statistical analysis, not advice. No result is guaranteed.

## In the database

**Updated daily**: new matches are added every day.

| | |
|---|---|
| **660,000+ matches** | ATP and WTA since 1968 |
| **Second tier** | Challenger since 1978, WTA 125 since 2012 |
| **Serve and return** | Aces, double faults, first and second serve, break points, since 1991 |
| **Point by point** | 1.8 million ATP points: serve speed, winners, unforced errors, since 2022 |
| **Rankings** | Every week since 1973 |
| **Elo** | A skill rating updated after every match, overall and by surface |
| **Weather and duration** | Temperature, wind, humidity |

## Tools

Your AI picks the right one for you.

| Tool | Returns |
|------|---------|
| `get_guide` | Schema and rules, read before writing SQL |
| `run_sql` · `run_multiple_sql` | Any read-only query, up to 5 at once |
| `match_preview` | Head-to-head, form, surface, serve and return, fatigue |
| `upcoming_matches` | Next matches, with odds |
| `win_probability` | Elo win probability and fair odds, by surface |
| `simulate_tournament` | Title chances for every player in a draw |
| `elo_rankings` | Current or all-time-peak Elo, by surface |
| `pressure_profile` | Break points, tie-breaks, deciding sets |
| `weather_profile` | Results by temperature, wind, humidity |
| `notable_facts` | Verified milestones, streaks, records |
| `rating_chart` | Elo or ranking chart, up to 4 players |

## Good to know

- No live scores.
- Read-only, 60 queries per minute, 500 rows per query.
- The data has a few gaps: [open an issue](../../issues) if a number looks wrong.
- An error message? See [troubleshooting](llms-install.md#when-a-call-is-refused).

Prefer a dedicated interface? [Open the web app](https://hawk-ai.io).

---

<div align="center">

[MIT](LICENSE) · [Data terms](DATA-TERMS.md) · Not affiliated with the ATP, WTA or ITF.

</div>
