# gethosted.no for AI agents

This repository connects AI agents to [gethosted.no](https://gethosted.no). With it, an agent can check and register domain names, change DNS records, and put a web app from a GitHub repository online with Slipp.

The agent never pays. When it orders something, we email a pay link to the person who owns the account. Nothing is bought until that person pays.

It holds:

- a Claude Code plugin with the MCP server and a skill that teaches the order flow
- a Cursor plugin with the same server and skill
- a Gemini CLI extension
- `server.json` for the official MCP Registry

## The server

| Address                           | Sign-in | What you get                                         |
| --------------------------------- | ------- | ---------------------------------------------------- |
| `https://gethosted.no/mcp`        | Yes     | Every tool, acting for one company or person.        |
| `https://gethosted.no/mcp/public` | No      | Search names, see prices, sign up and read the docs. |

Both use Streamable HTTP. Sign-in is OAuth: when you connect, a gethosted.no page opens, you sign in, pick who the agent works for and press Allow. No client ID or secret is needed.

The full docs are at [gethosted.no/en/docs/mcp](https://gethosted.no/en/docs/mcp).

## Claude Code

Install the plugin. It adds the server and the order skill.

```sh
claude plugin marketplace add getonnet/gethosted-plugins
claude plugin install gethosted@gethosted
```

Then start Claude Code, run `/mcp`, pick `gethosted` and sign in.

To add only the server, without the skill:

```sh
claude mcp add --transport http --scope user gethosted https://gethosted.no/mcp
```

## Claude desktop and claude.ai

1. Open Customize, then Connectors.
2. Press Add, then Add custom connector.
3. Paste `https://gethosted.no/mcp` as the URL and press Add.
4. Press Connect and sign in.

On Team and Enterprise plans an Owner adds it first, under Organization settings, then Connectors. Members then press Connect in their own list.

## Cursor

[Add gethosted to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=gethosted&config=eyJ1cmwiOiJodHRwczovL2dldGhvc3RlZC5uby9tY3AifQ%3D%3D)

Or add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project:

```json
{
  "mcpServers": {
    "gethosted": {
      "url": "https://gethosted.no/mcp"
    }
  }
}
```

Cursor shows a Connect button next to the server. Press it to sign in.

## VS Code

```sh
code --add-mcp '{"name":"gethosted","type":"http","url":"https://gethosted.no/mcp"}'
```

Or open the Command Palette, run MCP: Add Server, pick HTTP and paste `https://gethosted.no/mcp`. VS Code asks you to sign in the first time an agent uses the server.

## Gemini CLI

Install the extension. It adds the server and a short guide for the agent.

```sh
gemini extensions install https://github.com/getonnet/gethosted-plugins
```

Or add only the server:

```sh
gemini mcp add --transport http gethosted https://gethosted.no/mcp
```

Then start Gemini CLI and run `/mcp auth gethosted` to sign in.

## Codex CLI

```sh
codex mcp add gethosted --url https://gethosted.no/mcp
codex mcp login gethosted
```

Or add this to `~/.codex/config.toml`, then run the login command:

```toml
[mcp_servers.gethosted]
url = "https://gethosted.no/mcp"
```

## Replit

1. Open Settings, then Integrations.
2. Under Your integrations, press Add custom, then Add personal MCP server.
3. Name it `gethosted`, paste `https://gethosted.no/mcp` and press Test & save. Sign in when asked.

## Lovable

1. Open Connectors.
2. Press Add custom, then MCP server.
3. Name it `gethosted`, paste `https://gethosted.no/mcp` as the Server URL and keep Auth on OAuth.
4. Press Add & authorize and sign in.

## Bolt

1. In the chat box on the home page, press +, then Connectors, then Manage connectors.
2. Pick Custom MCP server.
3. Name it `gethosted`, paste `https://gethosted.no/mcp`, set Transport to HTTP and Authentication to MCP OAuth.
4. Press Connect and sign in.

## v0

1. In the prompt box, press +, then MCPs.
2. Add a custom server named `gethosted` with the URL `https://gethosted.no/mcp`.
3. Pick OAuth as the authentication and sign in.

## Base44

You need the Builder plan or higher.

1. Press your workspace name at the bottom left, then Account settings, then Builder.
2. Under MCP Connections, press Add custom MCP.
3. Name it `gethosted`, paste `https://gethosted.no/mcp` and set Authentication to OAuth.
4. Press Authorize & Add and sign in.

## Disconnect

Remove the agent on the Agents page at gethosted.no. Access stops at once.

## License

MIT. See [LICENSE](LICENSE).
