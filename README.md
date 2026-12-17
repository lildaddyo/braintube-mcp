# BrainTube MCP Server

This repository holds the public listing for the hosted BrainTube MCP server: connection docs, the MCP registry entry (`server.json`) and the security policy. The server is a hosted service; its source is not published.

**Save once. Query anywhere.** BrainTube compiles what you watch, read and listen to — YouTube videos, podcasts, articles, PDFs — into a persistent, searchable knowledge base, and this MCP server lets your AI search it and save to it over one endpoint.

- **Endpoint:** `https://mcp.brain-tube.com/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.0 (authorization code + PKCE) or a BrainTube API key via `X-BrainTube-Token` header
- **Discovery:** [`/.well-known/oauth-protected-resource`](https://mcp.brain-tube.com/.well-known/oauth-protected-resource) · [`/.well-known/oauth-authorization-server`](https://mcp.brain-tube.com/.well-known/oauth-authorization-server)

## What it does

Your AI can search and cite your own corpus instead of starting every conversation cold:

- **Semantic + keyword search** over everything you've saved, with citations back to the source
- **Save from your AI** — your AI can save what it finds into BrainTube, add notes and tag items in the same session
- **Read a YouTube video from its link** — `watch_video` returns the parts of the transcript that answer your question, each with a link that opens the video at that second, and saves the video to your library
- **Related items and session context** across your corpus
- **Per-user isolation** — JWT-scoped access; your library is yours, and nobody else sees it unless you make a Brain public

## Quickstart

1. Create an account at [brain-tube.com](https://brain-tube.com) and get an API key (or use OAuth from a compatible client).
2. Add the server to your MCP client:

```json
{
  "mcpServers": {
    "braintube": {
      "type": "http",
      "url": "https://mcp.brain-tube.com/mcp",
      "headers": { "X-BrainTube-Token": "bt_..." }
    }
  }
}
```

Tested with Claude and ChatGPT; any client that speaks MCP streamable HTTP uses the same endpoint. In clients with OAuth support, just add the endpoint URL and sign in when prompted.

**Claude Code** — one command:

```bash
claude mcp add --transport http --scope user braintube https://mcp.brain-tube.com/mcp   --header "X-BrainTube-Token: bt_..."
```

**Claude.ai** — Customize → Connectors → + Add → Add custom connector, paste the endpoint, sign in. No API key needed.

**ChatGPT** — Settings → Plugins → Add → Add custom MCP server. Paste `https://mcp.brain-tube.com/mcp`, choose OAuth, tick the risk box, Create, then Connect and sign in to BrainTube. No API key needed. ChatGPT uses the `search` and `fetch` tools and cites each answer back to your saved item.

**Tool profiles** — by default a session gets the everyday tools (search, exact-text `grep`, read and save), plus `braintube_find_tools` and `braintube_run_tool`, which reach the other read-only tools on demand. To register every tool directly, add `?tools=full` to the endpoint (`https://mcp.brain-tube.com/mcp?tools=full`) or send the header `X-BrainTube-Tools: full`.

Step-by-step setup for each client, plus how BrainTube compares with other MCP memory servers: [How to give Claude long-term memory with MCP](https://brain-tube.com/guide/give-your-ai-memory-mcp).

## Plugin skills

Installed as a plugin, BrainTube adds six skills and four commands that tell your AI how to use the tools well. They contain instructions only: no scripts, no hooks, nothing that runs on your machine.

Install in Claude Code (2.1.275 or later):

```
/plugin install braintube --marketplace lildaddyo/braintube-mcp
```

On an older Claude Code, add the marketplace first: `/plugin marketplace add lildaddyo/braintube-mcp`, then `/plugin install braintube@braintube`. The plugin also connects the BrainTube server; sign in when prompted.

- **read-youtube-link** — when you share a YouTube link or ask what a video says, it calls `watch_video` and answers from the transcript. A video that is not in your library yet is saved first, which uses one of your plan's included saves or credits; the skill tells you when that happened.
- **check-saved-library** — when you ask about your own saved content, it picks the right search tool and answers from the passages it returns.
- **cite-moments** — every point taken from a video gets the link that opens it at that second; other items are cited by title and link.
- **research-brief**: a cited synthesis across your saved items. Where sources disagree, it shows both sides and says which statement is newer.
- **project-context**: in Claude Code or Cowork, finds what you saved about the project's libraries and topics and offers it as context (written to CLAUDE.md only if you say so).
- **save-anything**: saves articles, pages, PDF text, notes or a session's findings to your library, with tags. Notes and tags change only when you ask.

Commands: `/bt-brief <topic>`, `/bt-context`, `/bt-save <url | text | findings>`, `/bt-digest [hours]`.

## Credentials: what goes where

- **Your BrainTube sign-in or API key goes only to BrainTube.** The plugin connects to `https://mcp.brain-tube.com/mcp/directory`, BrainTube's own server (domain `brain-tube.com`) and the same build as the BrainTube connector in Claude's directory. OAuth is the default and needs no key. If you use an API key instead, it is a **BrainTube** key (`bt_...`, from app.brain-tube.com → Settings → AI Integrations), sent in the `X-BrainTube-Token` header to that same host and nowhere else.
- **Optional third-party keys BrainTube receives.** The plugin's build leaves these two tools out; they exist on the general endpoint (`/mcp`). Two optional tools take another company's key so BrainTube can import your content: `set_notion_api_key` (a **Notion** integration token) and `connect_readwise` (a **Readwise** access token). If you use them, BrainTube receives that key, stores it encrypted for your account, and uses it only to call Notion's or Readwise's API to import your pages or highlights. You can leave both unused. The plugin never reads environment variables, files or other credentials from your machine.

## AI models that write answers

Most tools return your saved passages and Claude writes the answer. A few tools send your request to another AI model, run by BrainTube's backend, that writes the text itself:

- `chat_with_brain` (answers from a public Brain) and `compile_knowledge` (concept articles): written by models from **OpenAI** and **Anthropic**, called by BrainTube's servers (some through the Lovable AI Gateway).
- Item summaries: written by **Anthropic Claude Haiku**, called by BrainTube's servers.
- Search uses **OpenAI** embeddings and query translation to find results; it does not write answers.

## Tools that change data

Read-only tools (search, grep, fetch, related, stats and similar) never change anything. These tools change data **in your own BrainTube account only**; none of them sends messages, publishes, pays or changes who can access your data:

- **Save / import:** `watch_video` (saves the video it reads unless you pass `save: false`), `ingest_content`, `bulk_ingest`, `import_youtube_videos`, `ingest_notion_page`, `ingest_notion_database`, `sync_readwise` add items to your library.
- **Edit / delete:** `add_note` saves or **replaces** an item's note; `tag_item` adds or **removes** tags; `toggle_bookmark` bookmarks or un-bookmarks; `set_search_preferences` changes your result size.
- **Connect accounts:** `set_notion_api_key`, `connect_readwise` store a third-party key (see above).
- **Create a key:** `generate_api_key` creates a new BrainTube API key for your account.
- **Maintenance:** `compile_knowledge`, `backfill_embeddings`, `recompute_salience`, `compute_centrality` rebuild derived data for your library.
- **Admin only** (not available to normal accounts): security and firewall tools that acknowledge alerts or change firewall rules.

Every one of these is marked as not read-only in its MCP tool annotations, so clients that show annotations can ask before running it. `add_note` (replaces a note), `tag_item` (removes tags) and `toggle_bookmark` (un-bookmarks) are not marked destructive: they change one field of your own item and can be set back.

## Links

- Website: [brain-tube.com](https://brain-tube.com)
- MCP setup guide: [brain-tube.com/connect](https://brain-tube.com/connect)
- Official MCP registry: `io.github.lildaddyo/braintube-mcp`
- Privacy: [brain-tube.com/privacy](https://brain-tube.com/privacy)
- Support: [brain-tube.com/contact](https://brain-tube.com/contact)
