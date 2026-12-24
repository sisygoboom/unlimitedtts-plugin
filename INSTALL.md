# Add UnlimitedTTS to your AI app

You need an UnlimitedTTS account with a plan. Every app uses the same address:

```text
https://mcp.unlimitedtts.com/mcp?auth=required
```

Your app opens UnlimitedTTS in the browser to sign in. Choose Allow, return to the app, and ask it to "find a calm voice on UnlimitedTTS and narrate this paragraph". Apps on your own computer appear on the sign-in page as an unverified desktop app with a port number. Allow it only if you started the sign-in yourself.

## Websites

- **Perplexity:** open Connectors, choose Add custom, then Add MCP connector. Paste the address, keep Streamable HTTP, and choose OAuth under Advanced. In a company workspace an admin must allow custom connectors first.
- **TypingMind:** open Plugins, then MCPs, then Add MCP, and paste the address. This covers the personal version at typingmind.com. Team workspaces use their own sign-in address, which we have to approve first.

## One-click install

Paste the link into your browser's address bar.

**Goose**

```text
goose://extension?type=streamable_http&url=https%3A%2F%2Fmcp.unlimitedtts.com%2Fmcp%3Fauth%3Drequired&id=unlimitedtts&name=UnlimitedTTS&description=Turn%20text%20into%20natural%20speech%20with%20your%20UnlimitedTTS%20plan
```

**LM Studio**

```text
lmstudio://add_mcp?name=unlimitedtts&config=eyJ1cmwiOiJodHRwczovL21jcC51bmxpbWl0ZWR0dHMuY29tL21jcD9hdXRoPXJlcXVpcmVkIn0%3D
```

**Cherry Studio** adds the server switched off. Turn it on under Settings, MCP Servers.

```text
cherrystudio://mcp/install?servers=eyJtY3BTZXJ2ZXJzIjp7InVubGltaXRlZHR0cyI6eyJ0eXBlIjoic3RyZWFtYWJsZUh0dHAiLCJ1cmwiOiJodHRwczovL21jcC51bmxpbWl0ZWR0dHMuY29tL21jcD9hdXRoPXJlcXVpcmVkIn19fQ%3D%3D
```

**VS Code**

```text
vscode:mcp/install?%7B%22name%22%3A%22unlimitedtts%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.unlimitedtts.com%2Fmcp%3Fauth%3Drequired%22%7D
```

**Cursor**

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=unlimitedtts&config=eyJ1cmwiOiJodHRwczovL21jcC51bmxpbWl0ZWR0dHMuY29tL21jcD9hdXRoPXJlcXVpcmVkIn0%3D
```

## Apps that load plugins

[agent-plugin](agent-plugin) follows the open Agent Plugins format and adds the narration skill as well as the tools.

- **Kiro:** in the Powers panel choose Add Custom Power, then Import power from a repository URL, and enter `https://github.com/sisygoboom/unlimitedtts-plugin/tree/main/agent-plugin`.
- **Google Antigravity:** add a custom MCP server, paste the address as the Server URL, and leave OAuth client on Automatic.

## Terminal apps

**OpenCode**

```bash
opencode mcp add unlimitedtts --global --url "https://mcp.unlimitedtts.com/mcp?auth=required"
```

```bash
opencode mcp auth unlimitedtts
```

**Jan**

```bash
jan cli mcp add unlimitedtts --type http --url "https://mcp.unlimitedtts.com/mcp?auth=required"
```

**Mistral Vibe CLI**

```bash
vibe mcp add unlimitedtts --url "https://mcp.unlimitedtts.com/mcp?auth=required"
```

## Settings files

**Cline**, in its MCP settings:

```json
{
  "mcpServers": {
    "unlimitedtts": {
      "type": "streamableHttp",
      "url": "https://mcp.unlimitedtts.com/mcp?auth=required"
    }
  }
}
```

**Zed**, in settings.json:

```json
{
  "context_servers": {
    "unlimitedtts": {
      "url": "https://mcp.unlimitedtts.com/mcp?auth=required"
    }
  }
}
```

**LibreChat** on your own computer at http://localhost:3080, in librechat.yaml. Keep the name `unlimitedtts`, because it is part of the sign-in address. A LibreChat server on its own domain needs our approval first.

```yaml
mcpServers:
  unlimitedtts:
    type: streamable-http
    url: https://mcp.unlimitedtts.com/mcp?auth=required
    requiresOAuth: true
```
