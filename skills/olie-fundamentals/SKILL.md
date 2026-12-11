---
name: olie-fundamentals
description: Core concepts and safe-usage rules for the Olie MCP tools (workspace, funnels, steps, cards, tags, statuses, forms, notebooks). Load before any Olie task, when the user mentions Olie, a funnel, a card code like ABC-123, a pipeline step, or asks Claude to read or change data in their Olie workspace.
---

# Olie fundamentals

Olie is a workspace where teams run processes as **funnels** (kanban pipelines) of **cards** (called "projects" in the API). Use the Olie MCP tools to read and change that data. This skill explains the model and the rules every other Olie skill relies on.

## Reply language

Reply in the user's language. Olie users are mostly Brazilian: use Portuguese (Brazil) when the user writes in Portuguese. Use the workspace's own names for funnels, steps and fields exactly as returned by the tools; do not translate them.

## Start every session

1. Call `me-tool` once to learn who the user is and which **workspace** (frame) the connection is bound to. Every tool only sees that workspace. If the user expects data from another workspace, explain that they must reconnect the connector and pick that workspace on the consent screen.
2. Call `today-tool` before reasoning about dates ("this week", "overdue", "yesterday"). Never guess the current date.

## Data model

| Concept | What it is | Key identifiers |
|---|---|---|
| Workspace (frame) | The tenant. One connection = one workspace. | from `me-tool` |
| Funnel (`project_funnel`) | A pipeline/board. Has steps, tags, statuses, access list, optional form. | integer `project_funnel_id` |
| Step (`funnel_step`) | A column of a funnel, ordered. May have a form, checklist, attachments, restrictions. | integer `funnel_step_id` |
| Card (`project`) | The unit of work: a deal, ticket, task, case. Can sit in several funnels. | `code` like `VND-42` **or** UUID; tools accept both |
| Card status | Global lifecycle of the card: 1 running, 2 paused, 3 finished, 4 cancelled. | integer |
| Funnel status | Per-funnel label with color, optionally "conclusive" (e.g. Won/Lost). Different from card status. | integer |
| Funnel tag | Per-funnel colored label. | integer |
| Checklist | Items attached to a step; cards tick them. `required` items gate progress. | integer |
| Restriction | Rule to enter (incoming) or leave (outgoing) a step: by step, tag, status or saved filter. | integer |
| Step blocking | A tag or status that blocks a card from a step. | integer |
| Dynamic form | Fields (edges) attached to a card, funnel, step, customer, contact or user. Same form in two places keeps separate answers. | `form_id`, edge `id` |
| Content | Chat-like timeline of a card (messages, logs, files), split in channels. | via `get-project-media-tool` |
| Notebook ("Caderno") | Tree of rich-text pages owned by a card, customer, contact or user. | `page_id` |
| Customer / Contact | Companies or people (CPF/CNPJ for customers) linked to cards. | customer UUID, contact integer |
| Execution | Time tracking (play/pause) of a user on a card in a step. | UUID |

## Finding things (never invent IDs)

- Card by code or name: `index-projects-tool` (`id` for exact code, `search` for text). Then `get-project-details-tool` for full data.
- Funnels: `index-project-funnels-tool` (`search` by name). Steps: `index-funnel-steps-tool`.
- Full funnel setup in one call: `get-project-funnel-configuration-tool`. Use it before changing a funnel.
- If a name matches several records, list the candidates and ask which one. Do not pick one silently.

## Safety rules

- **Read before write.** Fetch the current state, then change only what was asked.
- **Confirm destructive actions.** Before deleting (steps, checklists, tags, statuses, executions, customers, contacts), archiving a funnel, or calling any `replace-*` tool (it overwrites the whole list), state exactly what will change and wait for a clear yes.
- **Incremental fields.** Tags, funnels, groups and children use `{"to_add": [...], "to_rem": [...]}`. Always send both keys (use `[]` when empty). Users use `{"user_id", "role", "action"}` items.
- **Do not set card status by guesswork.** Workspaces often drive status with automations. Change it only when the user asks.
- **Bulk changes.** For more than ~10 records, show the plan (count and sample) and confirm before running.
- **Permissions.** Tools follow the user's permissions in Olie. On `permission_required`, tell the user which permission is missing (the error carries it) and that a workspace admin can grant it. Do not retry.

## Errors

Errors carry a stable snake_case slug (`message` or `code`) and a human text. Branch on the slug:

- `*_not_found` / `*_model_not_found`: wrong ID or a record from another workspace. Search again by name.
- `validation_errors`: read the `validation` map, fix the input, retry once.
- Restriction or blocking errors on a move: explain which rule blocked it (the error lists requirements/blockings) and what the user must do (answer a form field, tick a checklist item, add a tag).
- `frame_max_limit` / limit errors: the plan limit was reached; tell the user, do not work around it.

## Related skills

- Building or changing a pipeline: `designing-funnels`.
- Creating, updating, moving cards and answering forms: `working-with-cards`.
- Writing documentation pages: `olie-notebooks`.
- "What do I have today?", metrics, time tracking: `daily-briefing`.
