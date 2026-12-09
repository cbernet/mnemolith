---
name: obsidian-notes
description: Create or edit notes in the user's Obsidian vault. Use this skill whenever the user asks to save, capture, or create a note, or says things like "make a note about this", "save this to my vault", "create an Obsidian note", "note this down", "turn this into a note". Also trigger when the user references their vault, wiki-links, or asks to update existing vault notes. Even if the user just says "note" or "save this", trigger if the context suggests they want to persist information to their knowledge base.
---

# Obsidian Note Creator

This is an Obsidian vault — a personal knowledge management system using markdown files. Create or edit notes directly in the vault, respecting its conventions.

## Locating the Vault

Before doing anything, find the vault's absolute path:

1. If the mnemolith `vault_path` tool is available, call it.
2. Otherwise, read the `OBSIDIAN_VAULT_PATH` environment variable from a shell on the user's machine.
3. If neither gives a path, ask the user for it.

Read and write notes with whatever file tools reach the user's machine: the Read, Write and Edit tools in Claude Code, the Filesystem extension in Claude Desktop. A sandbox that runs elsewhere (such as code execution on claude.ai) cannot see the vault. If no tool can reach the vault, say so and give the note's text in the reply instead of writing it somewhere else.

## Structure

Check the actual folder structure before placing a note. Respect it; put the note in the best folder. If no folder is a good match, put it at the root of the vault.

## File Format

All content files are markdown (`.md`). When creating or editing notes:

- Use standard markdown syntax, check that the syntax is correct
- Add empty lines before and after blocks
- Do not add an empty line between list items
- Use `[[wiki-style links]]` for linking between notes
- Use tags with `#tag-name` syntax

## Note Structure

Do not write the note title as an H1 heading: Obsidian already displays the filename as the title.

Instead, put the title in the filename. Choose one that reads well and works on all filesystems:

- no special characters other than spaces
- capitalize the words of the title

Start the note with the front matter block:

```
date: 2026-01-24
type: ressources thérapeutiques
tags: #tag-one #tag-two
related: [[Existing Note]] [[Another Note]]
```

Do not put the front matter in a code block and do not create YAML properties — that would deactivate the wiki-links. Write it in plain text as shown above.

Then a blank line, followed by the note body.

## When to Use Wiki-Links

Only use `[[wiki-links]]` for actual notes in this vault:

- Use wiki-links to reference other notes that exist or should exist in the vault
- **Do NOT use wiki-links for**: author names in frontmatter (use plain text), external references, URLs, people outside the vault, generic terms that aren't note files, metadata fields unless explicitly linking to an existing note

## Resolving Wiki-Links

Wiki-links are vault-wide references, not path-based. When encountering `[[Note Name]]`, do NOT assume the target is in the same directory — Obsidian searches the entire vault. To find a link target, search the vault by filename, skipping `.obsidian/`: with a shell, `find "<vault>" -name '*Note Name*.md' -not -path '*/.obsidian/*'`; without one, the file tools' search (the Filesystem extension has one). The mnemolith `search` tool finds notes by content, which helps when the exact name is unknown.

## Working with Notes

1. Respect the existing folder structure
2. Use clear, descriptive filenames
3. Consider whether new content should be a separate note or added to an existing one
4. Search for related notes and propose wiki-links if they genuinely add value
5. Daily notes follow the format `YYYY-MM-DD.md` in the root directory
6. Match the user's language (the vault is bilingual French/English)
7. Be concise — vault notes should be scannable and useful months later
8. When distilling a conversation, focus on key insights, decisions, and action items
