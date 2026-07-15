# AI-Powered Request-to-Ticket Translator

Transforming raw, unstructured user requests — Slack messages, support tickets, and customer complaints — into structured, engineering-ready Jira tickets.

## Problem

For product managers, one of the most repetitive parts of the job is translating vague, emotional, or poorly worded requests into clear engineering tickets. This manual triage is slow, inconsistent, and prone to two failure modes:

- **Under-specification** — tickets missing acceptance criteria, priority justification, or reproduction details, forcing engineers to chase down context
- **Priority inflation** — urgent-sounding language ("ASAP", "URGENT", all caps) getting treated as high priority regardless of actual business impact

## Solution

A system prompt + workflow that uses **Claude** to classify, structure, and prioritize raw requests, then creates the ticket directly in **Jira** via API (using the Atlassian MCP integration).

### What it does

1. **Classifies** the request: Bug / Feature Request / Question / Spam-Not Actionable
2. **Identifies the underlying need** — not just the literal wording
3. **Splits bundled requests** into separate tickets if multiple issues are mixed together
4. Writes a **clear, action-oriented title** (under 10 words)
5. Writes a **2-3 sentence description** with context and impact
6. Writes **3-5 testable acceptance criteria**
7. Assigns **priority (P0-P3)** based on actual impact, not tone
8. Assigns relevant **labels** (bug, feature, ux, performance, integration, documentation, customer-escalation)
9. Creates the ticket **directly in Jira** via API

### Key design decisions

- **Never inflate priority based on urgent-sounding language alone.** Priority is scored on actual impact (blocks core functionality, revenue, security) and workaround availability — not on how the request is phrased.
- **Ask ONE clarifying question when a field can't be filled confidently**, instead of guessing and producing a low-quality ticket.
- **Preserve technical details exactly as given** (error messages, steps to reproduce) — no lossy paraphrasing.
- **Auto-split bundled requests** so multi-issue messages don't become vague, catch-all tickets.

## Example

**Input (raw Slack message):**
> hey the export button on the dashboard just spins forever and nothing downloads, this is the third time this week, our client demo is tomorrow and I NEED this fixed ASAP!!

**Output (structured Jira ticket):**

| Field | Value |
|---|---|
| Classification | Bug |
| Title | CSV Export Hangs Indefinitely on Large Datasets |
| Priority | P1 — significant friction, recurring, no workaround (not P0 — urgency in tone doesn't override actual impact assessment) |
| Labels | bug, performance |

See [`example-1.md`](example-1.md) for the full ticket output, and the screenshots below for the actual before/after.

**Before — raw input:**

![Raw Slack message input](raw-input.png)

**After — structured Jira ticket:**

![Structured Jira ticket](jira-ticket.png)

## Tech stack

- **Claude** (Anthropic) — classification, reasoning, and ticket structuring
- **Jira REST API** — ticket creation
- **MCP (Model Context Protocol)** / Atlassian Rovo — connects Claude to Jira directly

## System prompt

The full prompt used to drive this workflow is in [`system-prompt.md`](system-prompt.md) (in this repo).

## Author

Deepak — [LinkedIn](https://linkedin.com/in/deepak-prdp)
