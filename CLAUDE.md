# Agent instructions for this vault

You are working inside an Obsidian "second brain" vault. It is plain Markdown organized so you can read and write it directly. Follow these conventions.

## Reading
- To answer a question, navigate by structure: people live in `<domain>/people/`, meetings in `<domain>/meetings/`, evergreen explainers in `wiki/concepts/`. Grep/read the relevant files rather than assuming.
- A person's `## Updates` log is the fastest way to catch up on what they've said/done over time.
- The meeting **note** is the digest; the matching file in `meetings/transcripts/` is the raw source. When accuracy matters, verify claims against the transcript.

## Writing notes
- Always start a note with YAML frontmatter matching the schema for its type (see `_templates/`).
- Filenames: meetings `YYYY-MM-DD-kebab-topic.md`; people/systems/concepts use the canonical display name in Title Case or kebab (be consistent within a folder).
- Link people, systems, and concepts with `[[wikilinks]]`. Prefer linking an existing canonical note over inventing a new spelling.
- **Never create empty notes.** A zero-content `Thing.md` hijacks every `[[Thing]]` link. If you reference something that has no page yet, either create it with real content or leave the `[[link]]` unresolved (that's fine).

## Attribution honesty (critical for ingested content)
- Only attribute a statement to a named person when the source clearly supports it. Auto-transcription mislabels speakers constantly.
- If unsure who said something, use an Obsidian callout instead of guessing:
  `> [!todo] Attribution unverified — speaker inferred from context, confirm before relying on this.`
- Mark machine-written attendee lists with `attendees_source: ingest-inferred`; a human flips it to `attendees_source: human-confirmed` after review.

## People-page weaving
After writing a meeting note, for each attendee who has a `people/` page, append a dated entry to their `## Updates`:
`### YYYY-MM-DD — [[meeting-note-filename|short title]]` followed by a 1-3 line summary of what they specifically said or committed to — only where the source supports it.

## Don't
- Don't put secrets, API keys, or credentials in vault notes.
- Don't reformat or mass-edit existing notes unless asked.
- Don't delete notes without confirming; archive to `raw/` instead.
