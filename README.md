# NPI Monitor plugin

NPI lookup for AI assistants: connect Claude Code, Cursor, Codex or any MCP client to [NPI Monitor](https://npimonitor.com), a read-only dataset of US healthcare provider NPIs.

This repo holds only the connection files. The server runs at `https://npimonitor.com/mcp`.

## Install

**Claude Code**

```
/plugin marketplace add khadimhussain0/npi-monitor-plugin
/plugin install npi-monitor@npi-monitor
```

**Cursor (Grok Build)**: add to `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "npi-monitor": { "url": "https://npimonitor.com/mcp" }
  }
}
```

**Codex**

```
codex mcp add npi-monitor --url https://npimonitor.com/mcp
```

**Any other MCP client**: add a remote (streamable HTTP) server with the URL `https://npimonitor.com/mcp`. No key, no sign-in.

## What it can do

| Tool | What it answers |
| --- | --- |
| `lookup_npi` | Status, name, specialty, addresses, Medicare PECOS enrollment and OIG exclusion status for 1 to 20 NPIs |
| `search_providers` | Active providers and organizations by name, with state, city and specialty filters |
| `validate_npi` | Whether a number passes the NPI check digit test and is in the registry |
| `get_provider_changes` | The weekly change history recorded for an NPI |
| `list_taxonomy_codes` | NUCC taxonomy codes by code or specialty name |

## Try it

- Look up NPI 1265478291 and tell me what it is and whether it is active.
- Is 1234567893 a valid NPI number?
- What is the taxonomy code for family medicine?

## Data

Built from public CMS NPPES, Medicare PECOS, Order and Referring, HHS-OIG LEIE and NUCC releases; every answer carries its data date. No patient data. Not affiliated with CMS, HHS or OIG. [Setup guide](https://npimonitor.com/mcp) · [Privacy](https://npimonitor.com/privacy) · [Terms](https://npimonitor.com/terms) · hello@npimonitor.com
