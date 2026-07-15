# Example 1: Dashboard CSV Export Bug

## Raw input

> hey the export button just spins forever and nothing downloads, third time this week, I NEED this fixed ASAP!!

*(Follow-up clarifying exchange: export format confirmed as CSV, dataset size confirmed as ~10K messages.)*

## Structured output

```
Classification: Bug

Title: CSV Export Hangs Indefinitely on Large Datasets

Description: Clicking the CSV export button on the dashboard causes it to spin
without completing or downloading a file when exporting a dataset of
approximately 10K messages. The user reports this has occurred 3 times this
week, suggesting the issue may be tied to larger dataset sizes causing a
timeout or failure in export generation. This is blocking the user's workflow.

Acceptance Criteria:
- Clicking CSV export on a 10K-message dataset triggers a successful download
  within an expected time threshold (e.g., <30s, or per defined SLA for large exports)
- If export fails or exceeds the time threshold, user sees a clear
  error/timeout message instead of an infinite spinner
- Root cause identified (e.g., backend timeout, memory limit, synchronous
  processing bottleneck) specifically for datasets at this scale
- CSV export verified working across at least 3 consecutive attempts at
  10K+ message scale
- No regression introduced to CSV export for smaller datasets or other
  export formats

Priority: P1 — Significant friction on a recurring, reproducible bug
affecting a core export path at scale, with no confirmed workaround. Not P0,
since it isn't confirmed to block revenue, security, or all core
functionality — urgency in the requester's tone was intentionally not used
to inflate priority.

Labels: bug, performance
```

## What happened next

This ticket was created directly in Jira via the Atlassian MCP integration — see [`../screenshots/`](../screenshots/) for the live ticket.

## Why this example is useful

- Shows the **clarifying question rule** in action (format + dataset size were confirmed before the ticket was finalized, rather than guessed)
- Shows **priority discipline** — despite "ASAP" and "NEED this fixed" in the original message, priority was set to P1, not P0, based on actual impact criteria
- Shows **preserved technical specificity** — the description ties the bug directly to dataset scale (10K messages) rather than genericizing it
