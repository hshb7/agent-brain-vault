# agent-brain-vault

An [Obsidian](https://obsidian.md) vault structured as a knowledge base your **AI agents can read and write** — a "second brain" that's plain Markdown, so any agent (Claude Code, a cron job, a local LLM) can navigate it the way you would.

No vector database. No proprietary format. Just folders, Markdown, frontmatter, and `[[wikilinks]]` — which *are* the retrieval index. At personal scale (hundreds to low thousands of notes) this beats RAG: it's transparent, greppable, diffable, and never drifts out of sync with itself.

> This repo is a **skeleton**. Clone it, rename the example domains to your own, point an agent at it, and start filling it in. The example files show the conventions; delete or replace them.

---

## Why this works

The idea (popularized by Andrej Karpathy among others): for personal knowledge, **a well-organized folder of Markdown + an agent that reads files** outperforms a vector store. Your structure carries the meaning:

- **Folders** = domains and note types (an agent knows `work/meetings/` holds meeting notes).
- **Filenames** = stable identifiers (`2026-01-15-sprint-standup.md`).
- **Frontmatter** = structured metadata an agent can filter on.
- **`[[wikilinks]]`** = the graph; people, systems, and concepts cross-reference each other.

An agent answers "what did Jane say about the billing service last week?" by reading `people/jane-doe.md` and recent `meetings/*.md` — no embeddings required.

---

## Quick start

1. **Clone & open**: clone this repo, then in Obsidian → *Open folder as vault* → select it.
2. **Rename domains**: `work-example/` → your company/context (e.g. `acme/`). Add more top-level domains as needed (`clientx/`, `personal/`, `research/`).
3. **Seed people & systems**: create a note per recurring person (`people/`) and per system/service/project you reference often (`systems/`). These become the link targets everything else points to.
4. **Point an agent at it**: open the vault folder in Claude Code (or your agent of choice). The included [`CLAUDE.md`](CLAUDE.md) tells the agent the conventions. Ask it to write meeting notes, update people pages, answer questions across the vault.
5. **(Optional) Automate ingestion**: this repo is vault-structure only. The pattern for auto-ingesting meetings/transcripts into this layout is described in [Wiring up automation](#wiring-up-automation) — bring your own connectors.

---

## Structure

```
.
├── CLAUDE.md            # how agents should read/write this vault
├── index.md            # vault home / map of content
├── _templates/         # note templates (meeting, person, system, concept, …)
├── <domain>/           # one top-level folder per context (work, client, personal, …)
│   ├── people/         # one note per person — the link hub (see People pages)
│   ├── systems/        # services, tools, codebases, processes you reference
│   ├── meetings/       # one note per meeting, + transcripts/ subfolder
│   │   └── transcripts/
│   └── projects/       # active workstreams / epics
├── wiki/               # cross-domain knowledge
│   ├── concepts/       # evergreen explainers
│   ├── syntheses/      # distilled write-ups across sources
│   └── decisions/      # decision records (ADR-style)
├── raw/                # low-signal / inbox
│   ├── _ingested/      # machine-written drops before they're filed
│   └── thoughts/       # quick captures
└── daily/              # daily notes (YYYY-MM-DD.md)
```

Underscore-prefixed folders (`_templates`, `_ingested`) sort to the top and signal "not normal notes."

---

## Conventions

### Frontmatter schemas

Every note opens with YAML frontmatter. Keep keys consistent so agents can filter on them.

| Note type | Required keys | Example |
|---|---|---|
| **Meeting** | `date`, `project`, `attendees`, `tags` | see [`_templates/meeting.md`](_templates/meeting.md) |
| **Person** | `aliases`, `project`, `role`, `tags` | see [`_templates/person.md`](_templates/person.md) |
| **System** | `project`, `tags` | see [`_templates/system.md`](_templates/system.md) |
| **Concept** | `tags` | see [`_templates/concept.md`](_templates/concept.md) |
| **Project** | `project`, `status`, `tags` | see [`_templates/project.md`](_templates/project.md) |

`attendees_source: ingest-inferred | chin-confirmed` is a useful pattern when a machine writes the note — it flags whether a human has verified the attendee list.

### People pages — the most important convention

A note per person under `<domain>/people/`. Two things make them powerful:

1. **`aliases:`** in frontmatter. Transcripts and notes refer to people inconsistently ("Mike", "Michael", "Mike M.", auto-transcription typos). Listing every spelling as an alias means `[[Michael]]` and `[[Mike M]]` both resolve to the one canonical page. **This is what makes auto-ingested meeting notes link cleanly.**
2. **A dated `## Updates` log.** Each meeting or interaction appends a `### YYYY-MM-DD — [[meeting-note]]` entry summarizing what that person said/did. Over time the page becomes a running history you (or an agent) can read top-to-bottom.

See [`work-example/people/jane-doe.md`](work-example/people/jane-doe.md).

### Wikilinks resolve by filename

Obsidian resolves `[[Name]]` to a file named `Name.md` (case-insensitive) **before** it checks aliases. So:
- Keep **canonical filenames** stable; rename intentionally.
- An exact-filename match always wins — which is why a stray empty `Name.md` can hijack links (see [Gotchas](#gotchas)).

### Meetings come in pairs

Each meeting is a **structured note** (`meetings/2026-01-15-topic.md`) plus an optional **raw transcript** (`meetings/transcripts/2026-01-15-topic-transcript.md`). The note links to the transcript. The note is what agents read; the transcript is the source of truth to verify against.

---

## Graph view

[`.obsidian/graph.json`](.obsidian/graph.json) ships a **color scheme** that separates the graph by domain and note type, so the graph is legible instead of a hairball:

- Each top-level domain gets its own hue (e.g. work = blue family, personal = green).
- Within a domain, note types vary by shade (people, systems, meetings).
- `wiki/` and `daily/` get their own accent colors.

Recolor by editing the `colorGroups` queries (e.g. `path:acme/people`). Colors are RGB integers.

**Important:** Obsidian overwrites `graph.json` on exit, so edit it with Obsidian **fully closed**, or change colors in the UI.

---

## Wiring up automation

This skeleton is the **destination**. The agent-brain pattern is: a process writes structured notes *into* this layout, and agents read *from* it. Common producers:

- **Meeting ingestion**: a job pulls a transcript (Granola, Otter, Zoom VTT, etc.), classifies it to a domain, and writes a `meetings/` note + transcript using [`_templates/meeting.md`](_templates/meeting.md). Drop machine output in `raw/_ingested/` first if you want a human/agent to review before filing.
- **Daily briefings / digests**: an agent reads recent notes and writes a `daily/` summary.
- **People-page weaving**: after a meeting note lands, an agent appends a dated entry to each attendee's `people/` page.

Keep secrets and company specifics **out** of the vault repo. A clean split: this vault is one repo; your automation scripts + API keys live in a separate private repo.

---

## Gotchas (learned the hard way)

- **Empty "phantom" notes hijack links.** Clicking an unresolved `[[Thing]]` in Obsidian can create an empty `Thing.md`. Because filename-match beats alias-match, that empty file then captures every `[[Thing]]` link and shows up as a node with lots of connections but no content. Fix: delete empty stubs, or set *Settings → Files & Links → Default location for new notes* and avoid click-to-create. Periodically sweep for zero-byte `.md` files.
- **Obsidian Sync / indexing keys on content, not mtime.** If you populate the vault by copying files in (e.g. `rsync -a`, which preserves timestamps), Obsidian may not re-index them and the graph/links look stale. Touching mtime isn't enough — change the content (even a trailing newline) to force a re-parse, or reopen the vault.
- **Set `newFileLocation`** in [`.obsidian/app.json`](.obsidian/app.json) so stray notes don't scatter into the vault root.
- **Canonical filenames over aliases for things you link a lot.** Rename the file, don't rely on an alias, when a target gets linked everywhere.

---

## License

[MIT](LICENSE) — do whatever you want with it.
