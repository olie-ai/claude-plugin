---
name: daily-briefing
description: Builds a briefing from Olie - the user's cards, overdue forecasts, cards waiting in each step, time tracked, and funnel metrics. Use when the user asks "what do I have today", "what is late", "summarize my week", "how is the sales funnel doing", "how long did this card stay in each step", or wants to start/stop a timer on a card.
---

# Daily briefing and metrics in Olie

Read `olie-fundamentals` first. Always call `today-tool` before any date math.

## "What do I have today?"

1. `me-tool` → user ID and workspace.
2. `index-projects-tool` with filters, running cards only (`status` equals 1):
   - Assigned to the user: `assignee` equals the user ID.
   - Overdue: add `funnel_forecast_date` less than today (this filter needs the funnel as argument; when unknown, fetch the cards and read forecast dates from details).
   - Waiting for a reply on a channel: `channel_awaiting_reply_since` is not null.
3. `get-my-project-executions-summary-tool` for the running timer and recent time (window up to 30 days).
4. Answer in short sections: **Overdue**, **Due today**, **In progress**, **Waiting reply**, **Timer**. Show card code + name + step. Cap each list at ~10 and say how many more exist.

## Funnel health

- `get-project-funnel-metrics-tool` with `project_funnel_id`, a date range and only the sections needed (`counts`, `steps_distribution`, `time_metrics`, `funnel_status`, `tags`). Requesting fewer sections is faster.
- Report: cards per step, bottleneck step (longest average time), conversion to conclusive statuses, notable changes. Keep numbers exact; do not extrapolate.

## One card's history

- `get-funnel-step-transitions-tool` → who moved it, when, from/to which step.
- `get-project-step-metrics-tool` → total time per step.

## Time tracking

- Start: `start-project-execution-tool` with `project_identifier` and `funnel_step_id` (the card must be in that step and the step must allow tracking). Starting a timer stops any other running timer of the user; say so.
- Stop: `finish-project-execution-tool`.
- Fix times: `update-project-execution-tool` (overlaps are rejected with `execution_time_conflict`).
- Delete: `delete-project-execution-tool` is permanent; confirm first.
