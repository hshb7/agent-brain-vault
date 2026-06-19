---
tags: [concept]
---

# Markdown as a knowledge graph

The premise of this whole vault: a folder of Markdown files, linked with `[[wikilinks]]`,
forms a knowledge graph that an agent can traverse — without a vector database.

## Why it matters
At personal scale (hundreds to low-thousands of notes), retrieval is a navigation
problem, not a similarity-search problem. The folder a note lives in, its filename, its
frontmatter, and its links already encode "what is this and how does it relate." An agent
that can `ls`, `grep`, and read files exploits all of that directly. You get transparency
(you can see exactly what it read), zero infra, and a store that never drifts out of sync
with itself. Reach for embeddings only when you genuinely need fuzzy "find things *like*
this" over a large corpus.

## Related
- [[markdown-as-knowledge-graph]]
