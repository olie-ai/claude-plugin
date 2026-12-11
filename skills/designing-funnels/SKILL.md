---
name: designing-funnels
description: Designs and configures Olie funnels (pipelines) end to end - steps, tags, funnel statuses, checklists, restrictions, blockings, attachments and access. Use when the user asks to create, set up, restructure, copy or review a funnel, pipeline, board, sales/support/onboarding process, or to add or reorder steps, tags, statuses or checklists in Olie.
---

# Designing funnels in Olie

Turn a process description into a working Olie funnel. Read `olie-fundamentals` first for the data model and safety rules.

## Workflow

### 1. Understand the process

Ask only what is missing (one short message, at most 3 questions):

- What moves through the funnel (deals, tickets, hires, orders)? This becomes the card term.
- The stages, in order, and what "done" means in each.
- Final outcomes (Won/Lost, Solved/Cancelled) → become **funnel statuses** marked conclusive.
- Labels the team uses to segment (priority, source, segment) → **tags**.
- What must be true before leaving a stage → **checklists** (light) or **restrictions** (strict).

If the user says "you decide", propose a sensible default and continue.

### 2. Check what exists

- `index-project-funnels-tool` with `search`: avoid duplicates. If a similar funnel exists, offer to adjust it instead.
- For an existing funnel, `get-project-funnel-configuration-tool` is the source of truth.

### 3. Present the plan, then build

Show a compact table: steps (order, name, short help text), statuses, tags, checklists, restrictions. Wait for a yes before creating, unless the user already asked you to "just do it".

Build in this order (each step depends on IDs from the previous ones):

1. `create-project-funnel-tool` with `name`, a short uppercase `prefix` (2–4 letters, becomes card codes like `VND-1`), `project_term`, and `steps[]` (all steps at once, in order).
2. `create-funnel-status-tool` for each outcome (`is_conclusive: true` for terminal ones) with a hex `color`.
3. `create-funnel-tag-tool` for each tag with a hex `color`.
4. `create-step-checklist-tool` per step that needs one (`required: true` only for real gates).
5. Restrictions (`create-step-restriction-tool`) and blockings (`create-funnel-step-blocking-tool`) last, only if asked. These tools may not exist on every server version; if missing, explain the rule and suggest configuring it in the Olie app.
6. Re-read with `get-project-funnel-configuration-tool` and report what was created with the funnel name and prefix.

### 4. Changing an existing funnel

- Rename/edit: `edit-project-funnel-tool`, `edit-funnel-step-tool` (partial; `null` clears a field).
- Add a step: `create-funnel-step-tool` with `order`. Reorder: `reorder-funnel-steps-tool` with **all** step IDs in the new order.
- Delete a step: `delete-funnel-step-tool` refuses when cards, restrictions, automations or goals depend on it. Report the dependencies; use `force` only after explicit confirmation. The last step of a funnel can never be deleted.
- Archive a funnel: `archive-project-funnel-tool` fails while cards are linked. Restore with `restore-project-funnel-tool`.
- Access: read with `get-project-funnel-access-tool`; `replace-project-funnel-access-tool` overwrites the whole list, so send current entries plus changes.

## Design guidance

- Keep 4–8 steps. Name steps by state ("Proposal sent"), not by action ("Send proposal").
- Use `help_text` on each step to say what the team must do there.
- Prefer checklists over restrictions; restrictions block moves and frustrate users when overused.
- Use funnel statuses for outcomes, not extra "Won"/"Lost" steps, unless the user wants them as columns.
- Respect the workspace limit of active funnels; on a limit error, suggest archiving an unused funnel.
