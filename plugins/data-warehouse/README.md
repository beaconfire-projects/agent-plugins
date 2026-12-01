# Beaconfireinc Data Warehouse Claude Code Plugin

Connects Claude Code to the Beaconfireinc Data Warehouse (DW) MCP server over Streamable HTTP. The server is **read-only**: it
answers from data replicated out of the Marketing System, so every change (create, update, cancel, delete, send) still goes through the
`marketing-system` plugin.

```text
https://api-data-warehouse-system.beaconfireinc.com/mcp
```

Sign in through the MCP panel (`plugin:data-warehouse:data-warehouse`) with your Beaconfire account. Each tool needs its own permission
string in your token (for example `marketing.candidate::read`); a tool you lack is rejected. Do not fall back to another server for it.

## Skills

- `marketing-query`: people, candidates (and their notes), positions, vendors, companies, vendor AMs, submissions, interviews, offers and the
  on-call trainer schedule. Start with `references/tool-boundary.md`.
- `interview-question-search`: search historical interview questions by words or meaning, rank the most frequently asked ones, and read the
  stored question document of one interview.
- `candidate-matching`: shortlist up to five people from the marketing pool for a job description, a position or reference interview questions.

## Relationship to the marketing-system plugin

The read-only lookups listed above used to be `marketing_*` tools of the `marketing-system` plugin (see its changelog, v0.43.0). They are no
longer there. Install both plugins: this one to find and read, `marketing-system` for every change and for reads that need a `version`.

## Differences from the Marketing System tools

DW has no per-user visibility rules (a permission string grants the whole table), so results can include people, positions or vendors the
Marketing System would hide from that user. It also leaves out rates, SSN, addresses, resume and attachment download links, audit history
and free-text notes of submissions, interviews and offers.

## Local test

```bash
claude --plugin-dir ./plugins/data-warehouse
```
