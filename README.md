# findlands for Claude

Ask Claude about plotted layouts and villa projects in and around Hyderabad, straight from the
Telangana RERA register as [findlands.in](https://findlands.in) lists it. For example: "valid HMDA
layouts in Maheshwaram", "villa projects within 10 km of the airport", "what has Verita Infra
registered?", or "how many projects are lapsed in Sangareddy?".

## What's inside

- **findlands connector** (`https://api.findlands.in/mcp`), read-only, with four tools: `guide`
  (what the data is and how fresh), `search`, `project` (one project in full, with its ads) and
  `totals`.
- **findlands-projects skill**, which tells Claude how to use them: check the data date, cite RERA
  numbers, and say when a distance is approximate.

## Install

In Claude Desktop or claude.ai: Customize → Plugins → Add → Upload plugin, and choose
`findlands-plugin.zip`. Then open the plugin and connect **findlands** under Connectors. No
sign-in is needed. In Claude Code:
`claude mcp add --transport http findlands https://api.findlands.in/mcp`.

## Data

The connector sends Claude's search terms to api.findlands.in and returns public RERA register data
and public Meta Ad Library ads. It needs no account, stores nothing about you, and keeps only the
caller's IP in memory for a few minutes to limit requests.
