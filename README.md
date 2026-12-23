# Support ticket routing and SLA escalation

[n8n portfolio](https://github.com/kertomaj) · Technical case study · 18 nodes

A support inbox needs both an initial owner and a follow-up when a response is overdue. Two independent triggers handle those tasks.

## Workflow overview

```mermaid
flowchart TD
  N0["Gmail intake"]
  N0 --> N1["Classify ticket"]
  N1 --> N2["Log deadline in Sheets"]
  N2 --> N3["Notify owner in Slack"]
  style N2 fill:#373080,color:#fff,stroke:#a5b4fc
```

A scheduled watcher reads the ticket log. For overdue tickets it calculates the escalation level and checks the last notification before routing a reminder.

## Test environment

Use a test Gmail inbox, an isolated sheet and private Slack channels. Map ticket ID, status, deadline and last notified level. Set the watcher interval explicitly and route director emails to a test mailbox.

## Example test

> An open ticket is 35 minutes overdue. Its last recorded notification is level 0.

Expect a team lead alert at level 1. Run the watcher again at the same level and check that it does not repeat the alert.

## Before deployment

The intended thresholds are owner at breach, team lead at 30 minutes and director at 60 minutes. Test closed tickets and missing deadlines before enabling the schedule.

---

This repository documents the design. The example describes expected behavior and uses synthetic data.
