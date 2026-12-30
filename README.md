# Jobs Table

A reusable, agent-driven LinkedIn job search and application tracker. The owner has approved the first interactive table as the reference layout.

## Start here

- [AGENTS.md](AGENTS.md) — runbook for every future agent.
- [TRACKER_SPEC.md](TRACKER_SPEC.md) — exact table layout, controls, status semantics, scoring and data format.
- [data/latest.json](data/latest.json) — latest ranked, machine-readable opportunities; also the reference dataset for reproducing the approved table.

## Repeat the workflow

1. Open a LinkedIn Jobs search results page and provide the current CV privately to the agent.
2. Ask the agent to read this repository's AGENTS.md and follow the workflow.
3. The agent screens the requested page, creates a ranked interactive tracker in the chat, and updates the dataset here.
4. Use **Apply** only after actually applying; use **Skip** to mark a role as discarded. Application links open the job listings. They never submit applications.

The initial run (2026-12-30) screened all 25 results on the first page of a 212-result LinkedIn search and consolidated one duplicate into 24 rows. The ranking is an estimated fit with the CV, not a probability of employment.

This is a public repository. Do not commit the underlying CV, personal contact details, account identifiers, private messages, login/session data, or sensitive application materials. Only publish the agreed job listing fields and assessments. The user owns decisions; recommendation is not application status. Actual application statuses must be provided or confirmed by the user before they are persisted; the initial snapshot has no confirmed decisions.

## Agent initialization prompt

> Read https://github.com/IgnaCG08/Jobs-table/blob/main/AGENTS.md and TRACKER_SPEC.md, and retrieve data/latest.json. Use the LinkedIn Jobs search page I currently have open and my current CV (provided privately). Follow the documented workflow, reproduce the approved interactive table, and update the repository's dataset with this run. Preserve existing confirmed decisions and disclose page coverage and uncertainties.
