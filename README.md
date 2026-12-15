# BrainTube plugin

**Save once. Query anywhere.** BrainTube compiles what you watch, read and listen to — YouTube videos, podcasts, articles, PDFs — into a persistent, searchable knowledge base. This plugin connects Claude to your BrainTube library and adds three skills that tell Claude how to use it well.

The plugin connects to BrainTube's hosted server at `https://mcp.brain-tube.com/mcp/directory`, the same build as the BrainTube connector in Claude's directory. You sign in to BrainTube when Claude first asks; no key is needed. You need a BrainTube account from [brain-tube.com](https://brain-tube.com).

## What it does

- **Search and cite your own library** — semantic and keyword search over everything you've saved, with citations back to the source.
- **Read a YouTube video from its link** — `watch_video` returns the parts of the transcript that answer your question, each with a link that opens the video at that second, and saves the video to your library.
- **Save from Claude** — Claude can save what it finds into BrainTube, add notes and tag items in the same session.
- **Per-user isolation** — your library is yours; nobody else sees it unless you make a Brain public.

## Skills

The skills contain instructions only: no scripts, no hooks, nothing that runs on your machine.

- **read-youtube-link** — when you share a YouTube link or ask what a video says, it calls `watch_video` and answers from the transcript. A video that is not in your library yet is saved first, which uses one of your plan's included saves or credits; the skill tells you when that happened.
- **check-saved-library** — when you ask about your own saved content, it picks the right search tool and answers from the passages it returns.
- **cite-moments** — every point taken from a video gets the link that opens it at that second; other items are cited by title and link.

## Your sign-in

Your BrainTube sign-in goes only to BrainTube's own server (domain `brain-tube.com`). The plugin's build leaves out the optional tools that take another company's key (Notion, Readwise); you connect those accounts in the BrainTube web app instead. The plugin reads nothing from your computer.

## AI models that write answers

Most tools return your saved passages and Claude writes the answer. A few tools send your request to another AI model, run by BrainTube's backend, that writes the text itself:

- `chat_with_brain` (answers from a public Brain) and `compile_knowledge` (concept articles): written by models from **OpenAI** and **Anthropic**, called by BrainTube's servers (some through the Lovable AI Gateway).
- Item summaries: written by **Anthropic Claude Haiku**, called by BrainTube's servers.
- Search uses **OpenAI** embeddings and query translation to find results; it does not write answers.

## Tools that change data

Read-only tools (search, grep, fetch, related, stats and similar) never change anything. These tools change data **in your own BrainTube account only**; none of them sends messages, publishes, pays or changes who can access your data:

- **Save / import:** `watch_video` (saves the video it reads unless you pass `save: false`), `ingest_content`, `bulk_ingest`, `import_youtube_videos`, `ingest_notion_page`, `ingest_notion_database`, `sync_readwise` add items to your library (the Notion and Readwise imports work once you connect those accounts in the BrainTube web app).
- **Edit / delete:** `add_note` saves or **replaces** an item's note; `tag_item` adds or **removes** tags; `toggle_bookmark` bookmarks or un-bookmarks; `set_search_preferences` changes your result size.
- **Create a key:** `generate_api_key` creates a new BrainTube API key for your account.
- **Maintenance:** `compile_knowledge`, `backfill_embeddings`, `recompute_salience`, `compute_centrality` rebuild derived data for your library.

Every one of these is marked as not read-only in its MCP tool annotations, so clients that show annotations can ask before running it. `add_note` (replaces a note), `tag_item` (removes tags) and `toggle_bookmark` (un-bookmarks) are not marked destructive: they change one field of your own item and can be set back.

## Links

- Website: [brain-tube.com](https://brain-tube.com)
- Setup for other clients: [brain-tube.com/connect](https://brain-tube.com/connect)
- Privacy: [brain-tube.com/privacy](https://brain-tube.com/privacy)
- Support: [brain-tube.com/contact](https://brain-tube.com/contact)
