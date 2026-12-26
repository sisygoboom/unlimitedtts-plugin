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

**LM Studio:** press Add. In a chat, open Integrations (the hammer), switch on mcp/unlimitedtts, then choose Authenticate. LM Studio 0.4.32 on Mac has a fault that stops sign-in finishing after you choose Allow. If that happens, update LM Studio and try again.

```text
lmstudio://add_mcp?name=unlimitedtts&config=eyJ1cmwiOiJodHRwczovL21jcC51bmxpbWl0ZWR0dHMuY29tL21jcD9hdXRoPXJlcXVpcmVkIn0%3D
```

**Cherry Studio:** press Install, then Run. When it says sign-in is required, choose Sign in at the top of the page, and approve it in the browser within three minutes. To find the server later, open Extensions, then MCP.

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

- **Kiro:** in the Powers panel choose Add Custom Power, then Import power from a repository URL, and enter `https://github.com/sisygoboom/unlimitedtts-plugin/tree/main/agent-plugin`. The Powers panel only appears with a project open. Then choose Authenticate under MCP Servers.
- **Google Antigravity:** add a custom MCP server, paste the address as the Server URL, and leave OAuth client on Automatic.

## Apps with a settings page

- **Jan:** open Settings, then MCP Servers, then Add MCP Server. Enter the name `unlimitedtts`, choose HTTP, paste the address, and press Save. Jan says the server needs authentication. Close that message and choose Sign in under the server. If the server is missing after you restart Jan, add it again.

## Terminal apps

**OpenCode**

```bash
opencode mcp add unlimitedtts --global --url "https://mcp.unlimitedtts.com/mcp?auth=required"
```

```bash
opencode mcp auth unlimitedtts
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

**Zed**, in settings.json. Then open Settings, AI, MCP Servers and choose Authenticate:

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
