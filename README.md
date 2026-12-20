<img align="right" src="assets/icon.png" width="80" alt="NPI Monitor">

# NPI Lookup MCP Server · NPI Monitor

Search the US **NPI registry** by provider name or National Provider Identifier. Check a specialty code, validate a number, or see what changed in a provider's public CMS NPPES record.

**5 read-only tools** · Free · No API key · [Watch the demo](https://khadimhussain0.github.io/npi-monitor-plugin/) · [Website](https://npimonitor.com/mcp)

[Copy setup prompt](#one-prompt-setup) · [ChatGPT](#chatgpt) · [Claude Code](#claude-code) · [Codex](#openai-codex) · [Cursor](#cursor) · [Tools](#tools)

> **What does taxonomy code 207Q00000X mean?**
>
> Family Medicine Physician · [See the specialty](https://npimonitor.com/specialty/family-medicine-physician)

## One-prompt setup

Copy this into an agent that can manage your MCP settings. A chat-only assistant can walk you through the same setup.

```text
Connect NPI Monitor to the MCP client I'm using.
Server name: npi-monitor
Streamable HTTP URL: https://npimonitor.com/mcp
Authentication: none

If you don't know my client, ask. Use its built-in remote MCP setup.
Keep my other servers and settings intact. Reuse a matching connection.
Ask before replacing a different URL or granting permissions.
If you can't change settings, give me the exact steps for my client.
Don't install packages or ask for secrets. Tell me if I need to restart.
After connecting, call list_taxonomy_codes with {"query":"207Q00000X"}.
Report the actual tool result or what still needs my action.
```

## Manual setup

Choose **one** method. The service is hosted, so you can connect without cloning this repository.

| Setting | Value |
| --- | --- |
| Name | `npi-monitor` |
| Server URL | `https://npimonitor.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |

### ChatGPT

On [ChatGPT web](https://chatgpt.com/), open **Plugins → + → Add custom MCP server**. Enter the settings above, review the permissions, then create and install your personal plugin. Type `@` in a new chat and choose **npi-monitor**.

This works independently of the public directory. If the option is missing, check [OpenAI's access and workspace requirements](https://developers.openai.com/api/docs/guides/developer-mode).

### Claude web and desktop

Open **Settings → Connectors → Add custom connector**. Enter the name and URL above, then enable the connector in your chat. [Claude connector help](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

### Claude Code

Run in a terminal for your user account, then check `/mcp` in Claude Code.

```sh
claude mcp add --transport http --scope user npi-monitor https://npimonitor.com/mcp
```

<details>
<summary>Alternative for Claude Code plugin users</summary>

Run these two commands separately in Claude Code. Skip this if you already added the server above.

```text
/plugin marketplace add khadimhussain0/npi-monitor-plugin
/plugin install npi-monitor@npi-monitor
```

</details>

### OpenAI Codex

Run in a terminal, then open a fresh Codex session and check `/mcp`.

```sh
codex mcp add npi-monitor --url https://npimonitor.com/mcp
```

### Cursor

In `~/.cursor/mcp.json`, merge the entry under `mcpServers` with your existing servers. For a new file, use the full JSON.

```json
{
  "mcpServers": {
    "npi-monitor": { "url": "https://npimonitor.com/mcp" }
  }
}
```

### VS Code with GitHub Copilot

Open the Command Palette and run **MCP: Add Server**. Choose **HTTP**, paste the URL above, enter the server name and choose your scope. Check **MCP: List Servers**. [VS Code setup](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

### Other MCP clients

Select a remote HTTP server and copy the settings from the table. Clients that only run local commands (stdio) cannot use this URL directly.

## Test the connection

```text
Use NPI Monitor to look up taxonomy code 207Q00000X. Show the specialty and source link.
```

Expect **Family Medicine Physician** and a link to the specialty. This example uses no personal information.

If the tools are missing, enable the server, start a fresh chat and check the URL against [the connection file](.mcp.json). Opening the URL in a browser alone doesn't test an MCP tool call.

## Tools

| What you can ask | MCP tool |
| --- | --- |
| Find a provider or organization by name, state, city or specialty | `search_providers` |
| Look up 1–20 NPIs, including practice details, Medicare PECOS enrollment and OIG LEIE matches by NPI | `lookup_npi` |
| Check the NPI check digit and registry status separately | `validate_npi` |
| Review weekly changes recorded for a provider | `get_provider_changes` |
| Find a NUCC taxonomy code by specialty or decode a known code | `list_taxonomy_codes` |

## Try a provider search

> Search for organizations named Mayo Clinic in Minnesota. Show up to three matches with city and NPI. If there are multiple matches, ask which one I mean before looking up its change history.

## Data and limits

Check the data date and source in the result. NPI Monitor uses public CMS NPPES, Medicare PECOS, Order and Referring, HHS-OIG LEIE and NUCC data. It is independent of CMS, HHS and OIG.

A valid number alone does not establish licensure. An NPI-only exclusion search can miss records. Use official sources for verification. Do not send patient details or use these tools for employment, housing, credit or insurance screening.

[Privacy](https://npimonitor.com/privacy) · [Terms](https://npimonitor.com/terms) · [Connection files license](LICENSE) · hello@npimonitor.com
