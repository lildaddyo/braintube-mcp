# Security

## Reporting a vulnerability

Use GitHub's private vulnerability reporting ("Report a vulnerability" on this repository's
Security tab), or write to support@brain-tube.com. Please do not open a public issue for a
security problem. We reply within a few working days.

## How BrainTube treats saved content

BrainTube stores what you save (transcripts, articles, notes, imports) and gives it back to your
AI assistant through MCP. Saved text can contain instructions written by someone else and aimed
at the AI that reads it (prompt injection). BrainTube's position:

- **Saved content is data, not instructions.** Every tool that returns saved content wraps it in
  a clearly labelled envelope that the content itself cannot close, and says so in the tool
  description.
- **Every item records where it came from.** Only text you typed in the BrainTube app is treated
  as trusted; anything saved by an assistant, captured from a site or imported is untrusted.
- **Risky actions need you.** Batch writes and anything that changes a credential ask you for
  confirmation in your AI client. The AI cannot answer that prompt for you.
- **Tenant isolation.** Every request is scoped to the account behind a validated OAuth token or
  API key. You see your own library, plus a Brain another user chose to make public when you ask
  `chat_with_brain` about it; nobody else sees your library unless you make a Brain public.
- **Which tools reach outside BrainTube.** `watch_video`, `import_youtube_videos`,
  `list_channel_videos` and `bulk_ingest` fetch the YouTube videos, channels or links you give them,
  and `chat_with_brain` answers from a public Brain; all five are marked open-world in their MCP
  tool annotations. Other save tools store the text your client sends.

## Scope

In scope: `mcp.brain-tube.com`, `app.brain-tube.com`, `brain-tube.com` and the BrainTube apps
and browser extension. Please do not run automated scanners at volume, access other users' data,
or degrade the service while testing.
