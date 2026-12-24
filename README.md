# UnlimitedTTS for Claude, Grok, Grok Bot and Cursor

Search [UnlimitedTTS](https://unlimitedtts.com) voices and turn text into expressive MP3 narration. Ask for a tone such as sad or excited, then listen to or download the recording.

## Set up

1. Install the plugin and connect UnlimitedTTS when prompted.
2. Sign in to your UnlimitedTTS account and allow access on the consent page. Sign-in uses OAuth with PKCE. There is no API key to copy.

### Claude Code

```
/plugin marketplace add sisygoboom/unlimitedtts-plugin
/plugin install unlimitedtts@unlimitedtts-plugins
```

Then run `/mcp`, choose UnlimitedTTS and sign in.

### Claude on the web and desktop

Add `https://mcp.unlimitedtts.com/mcp?auth=required` as a custom connector, then press **Connect** and sign in. This adds the voice and recording tools without the narration skill.

### Other AI apps

[INSTALL.md](INSTALL.md) has links and settings for VS Code, Cursor, OpenCode, Perplexity, TypingMind, LM Studio, Goose and more.

## Usage

Creating audio uses your UnlimitedTTS plan's speech quota.

## Try it

- "Find the Explainer voice."
- "Use Explainer to say 'I wish we had more time' sadly."
- "Check on my recording."

Finished recordings come back as a temporary MP3 link. Anyone with the link can open it until it expires.

## What's inside

| Path | Purpose |
|---|---|
| `mcp.json` | Hosted MCP server address and public OAuth client ID for Grok and Cursor |
| `skills/narrate` | How to pick voices, add delivery cues and follow a recording |
| `.claude-plugin` | Claude plugin manifest, server address and marketplace listing |
| `.cursor-plugin`, `.grok-plugin` | Plugin manifests |
| `agent-plugin` | The same skill and server address in the open Agent Plugins format, for Kiro and other apps that read it |
| `INSTALL.md` | Setup for other AI apps |

The server provides four tools: `tts_voices`, `tts_create`, `tts_status` and `tts_cancel`.

## Disconnect

Remove access at any time from your UnlimitedTTS account settings.

## Privacy and support

Read the [privacy policy](https://unlimitedtts.com/privacy/). For help, visit [UnlimitedTTS support](https://unlimitedtts.com/support/) or email support@unlimitedtts.com.

## License

[MIT](LICENSE). This covers the plugin files. The UnlimitedTTS service has its own terms.
