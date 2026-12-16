---
name: save-anything
description: Save content into the user's BrainTube library from the conversation. Use when the user says "save this to BrainTube", "remember this article", "add this PDF/page/note to my library", "save what we found", "tag this", or "add a note to that video". For a YouTube link use read-youtube-link instead.
---

# Save to BrainTube

## Pick the tool

| What to save | Tool |
|---|---|
| A YouTube link | `watch_video` (see read-youtube-link) |
| An article, page, PDF text, note, or findings from this session | `ingest_content` |
| Several items at once | `bulk_ingest` |
| A note on an item already saved | `add_note` |
| Tags on an item already saved | `tag_item` |

## ingest_content

- `title`: the real title, or a clear one you write for a note.
- `content`: the full text the user gave or that you fetched. For session findings, a clean write-up with its sources.
- `source_url`: always when there is one. It is how duplicates are caught.
- `source_type`: `article`, `web`, `pdf`, `note`, `research_paper`, `synthesis` (for your own write-ups) and so on.
- `tags`: two to four short lowercase topic tags.
- Report the result in one line: saved, or already in the library.

## Care

- Save only when the user asks. Never save on your own initiative.
- `add_note` **replaces** the item's existing note. If the item may already have one, read it first (`fetch`) and ask before overwriting.
- `tag_item` with `remove` deletes tags; only remove what the user named.
- Content you write is stored as agent-written and labelled that way in the app. Say so if the user asks.
