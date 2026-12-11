---
name: working-with-cards
description: Creates, finds, updates and moves Olie cards (projects), answers their dynamic forms, links customers and contacts, and posts updates to card content. Use when the user asks to open/create a card, deal, ticket or task in Olie, move a card to another step, change tags, assignees, impact or forecast date, fill in form fields, log a note on a card, or search cards with filters.
---

# Working with cards in Olie

Read `olie-fundamentals` first for identifiers, incremental fields and safety rules.

## Find cards

- Exact code: `index-projects-tool` with `id: "VND-42"`.
- Text: `index-projects-tool` with `search` (matches name or code).
- Structured: `filters[]` with `field`, `operator`, `value`, e.g. cards in a funnel (`funnels` contains), with a tag (`funnel_tags`), assigned to someone (`assignee`), created after a date (`created_at`). Unknown fields are rejected; the tool description lists the allowed operators per field.
- Cards of one step: `get-projects-in-step-tool`.
- Full data of one card: `get-project-details-tool`. Index tools only return basic fields.

## Create

- Fast path: `quick-create-project-tool` with `name`, optional `funnel_step_id` (places the card in that step), `customer_id`, `contact_id`, `description`, or `from_project_template_identifier` to start from a template card.
- Full path: `create-project-tool` when you also need tags, users, forecast dates or form answers. Send `funnels` and `tags` together: `{"to_add": [id], "to_rem": []}`. A funnel tag only works on a card linked to that funnel.
- Copy an existing card: `clone-project-tool` with the `clone_*` flags the user wants.
- After creating, report the generated **code** (e.g. `VND-43`).

## Update

- `edit-project-tool` is incremental: send only the fields that change. `funnel_status` updates one funnel per call.
- Do not send `status` unless the user explicitly asks to pause, finish or cancel the card.

## Move between steps

1. Resolve the target `funnel_step_id` with `index-funnel-steps-tool`.
2. `move-project-to-funnel-step-tool` with `project_identifier` and `funnel_step_id`. Keep `unlink_others: true` (default) unless the funnel allows multiple steps and the user wants the card in both.
3. If the move is refused, the error lists the restriction, blocking or required checklist/form. Explain it in plain words and offer to fix the cause (answer the field, add/remove the tag), then retry once.

## Forms (custom fields)

1. `get-model-dynamic-forms-tool` with `model: "project"` and the card ID → lists every form on the card and returns a ready `target` for each place (card form, funnel form, step form, loose form).
2. `get-form-tool` with the `form_id` → field IDs (edges), types, options and conditions.
3. `get-form-answers-tool` with the `target` → current answers.
4. `set-form-answers-tool` with the same `target` and `form_answers: [{"id": <edge id>, "answer": ...}]`. Write only the fields the user asked for. For select fields use one of the listed `options`.

## Content (timeline)

- Read: `get-project-media-tool` (main channel by default; pass `channel_id` for another channel).
- Post a short update: `save-media-tool` with `text`. Use it for events ("Call done, client asked for a new quote"). Long documentation belongs in the card notebook (`olie-notebooks`).

## Customers and contacts

- Search before creating: `index-customers-tool`, `index-contacts-tool`.
- `create-customer-tool` needs `name`, `document_type` (1 CPF, 2 CNPJ) and `customer_type` (1 headquarters, 2 branch, branch needs `parent_id`).
- `create-contact-tool` needs only `name`. Link to the card with `customer_id` / `contact_id`.
- Handle personal data (document, phone, email) only as the user provides it; do not copy it into notes or other cards.
