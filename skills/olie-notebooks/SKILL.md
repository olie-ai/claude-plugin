---
name: olie-notebooks
description: Reads and writes Olie notebook ("Caderno") pages attached to cards, customers, contacts or users, using block-level edits. Use when the user asks to document a card, write specs, meeting notes, a summary or a playbook in Olie, update a notebook page, or read what is written in a card's Caderno.
---

# Olie notebooks (Caderno)

A notebook is a tree of rich-text pages owned by a card, customer, contact or user. It is the place for long, living documentation. The card content timeline is for short events.

## Read

1. `get-notebook-tool` with `model_type` (`project`, `customer`, `contact`, `user`) and `model_id` (card code/UUID, customer UUID, contact integer, user UUID). It returns the page tree and `default_page_id` (the main page).
2. `read-notebook-page-tool` with `page_id` → blocks, each with a `ref` like `3:a1b2c3d4`, its Markdown, and the page `revision`.

## Write

- Record has no notebook (`notebook: null`): `create-notebook-page-tool` with `model_type` + `model_id` creates the notebook, its empty main page, and your page. Prefer writing on the main page when it is empty: after creating the notebook, fill the main page with `edit-notebook-page-tool` instead of leaving it blank.
- New page: `create-notebook-page-tool` with `name`, `markdown`, optional `parent_id`. One page per topic ("Meeting notes 2026-03-10", "Technical details"). Check the tree first; edit an existing page instead of creating a duplicate.
- Edit a page: always read it first, then `edit-notebook-page-tool` with `page_id`, `base_revision` (the revision you read) and `operations[]`:
  - `replace_text` for small plain-text fixes (no Markdown, must occur once).
  - `replace_block` with a `ref` to rewrite a block; copy unchanged text verbatim.
  - `insert_blocks` with `after_ref` or `position: "start" | "end"` to add content.
  - `delete_blocks` with `refs` to remove (confirm with the user first if it removes their text).
- Never resend the whole page. After every write, use the returned `revision` and `blocks` for the next edit; refs change after each write.
- On `thread_content_block_conflict` or `thread_revision_conflict`, the error returns the current page: redo the edit on it. Do not loop more than twice; report the conflict.

## Style

- Write in the user's language, plain and scannable: headings, short paragraphs, bullet lists.
- Business docs for non-technical readers on the main page; technical detail on a separate page.
- Tell the user which pages you created or changed.
