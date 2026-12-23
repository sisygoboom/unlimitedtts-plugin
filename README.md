# UnlimitedTTS for Grok, Grok Bot and Cursor

Search [UnlimitedTTS](https://unlimitedtts.com) voices and turn text into expressive MP3 narration. Ask for a tone such as sad or excited, then listen to or download the recording.

## Set up

1. Install the plugin and connect UnlimitedTTS when prompted.
2. Sign in to your UnlimitedTTS account and allow access on the consent page. Sign-in uses OAuth with PKCE. There is no API key to copy.

Creating audio uses your UnlimitedTTS plan's speech quota.

## Try it

- "Find the Explainer voice."
- "Use Explainer to say 'I wish we had more time' sadly."
- "Check on my recording."

Finished recordings come back as a temporary MP3 link. Anyone with the link can open it until it expires.

## What's inside

| Path | Purpose |
|---|---|
| `mcp.json` | Hosted MCP server address and public OAuth client ID |
| `skills/narrate` | How to pick voices, add delivery cues and follow a recording |
| `.cursor-plugin`, `.grok-plugin` | Plugin manifests |

The server provides four tools: `tts_voices`, `tts_create`, `tts_status` and `tts_cancel`.

## Disconnect

Remove access at any time from your UnlimitedTTS account settings.

## License

[MIT](LICENSE). This covers the plugin files. The UnlimitedTTS service has its own terms.
