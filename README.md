# Order Delay Alerting (n8n)

A small, self-contained n8n workflow demonstrating a common business-automation pattern: **detect a schedule slip early, classify its severity, and route the right notification to the right people** - before it becomes an escalation.

This is a **sanitized demo**, rebuilt from scratch to show the pattern in isolation. It contains no client data, no production credentials, and no proprietary business rules - just the architecture and generic example logic.

## What it does

```
Schedule trigger (daily)
        |
        v
Read open orders (Google Sheets)
        |
        v
Classify delay severity (Code)
        |
        v
Filter: needs an alert?
        |
        v
Build alert message (Code)
        |
        v
If: critical?  --yes--> Escalation email (owner + escalation team)
        |
        no
        |
        v
Standard email (owner only)
        |
        v
Log alert sent (Google Sheets)
```

A separate branch listens on n8n's built-in **Error Trigger** and sends a notification to an ops channel whenever any node in the workflow fails, so failures are visible instead of silent.

## Why this pattern

Most operational alerting problems reduce to the same shape:

1. Pull the current state of some tracked entities (orders, tickets, shipments, tasks - anything with a "promised by" date).
2. Apply a business rule to classify how far off-track each one is.
3. Only alert on what actually needs attention (avoid alert fatigue).
4. Branch the notification by severity - not every delay deserves the same audience.
5. Log what was sent, to keep an audit trail (checking this log to skip repeat alerts is a natural next step, not included in this demo).
6. Handle errors as a first-class path, not an afterthought.

This structure scales from a two-person team tracking deliveries in a spreadsheet up to a multi-branch production system with dozens of nodes - the shape doesn't change, only the thresholds and data sources do.

## Stack

- **n8n** (workflow engine)
- **Google Sheets** (data source + audit log)
- **Gmail** (notification channel)
- Plain JavaScript in n8n Code nodes for the business logic

## Running it yourself

1. Import [`workflow/order-delay-alerting.json`](workflow/order-delay-alerting.json) into an n8n instance.
2. Connect your own Google Sheets and Gmail credentials.
3. Point "Sheets: Read Open Orders" at a sheet with columns: `orderId`, `promisedDate`, `status`, `ownerEmail`.
4. Adjust `SEVERITY_THRESHOLDS` in the "Classify Delay Severity" node to your own tolerance for lateness.

## What's intentionally left out

This repo shows the *shape* of a production alerting system, not a specific implementation for any client or industry. Real deployments I've built extend this pattern with:

- Multi-stage classification across several tracked milestone types
- Automatic escalation timing and reminder cadences
- Executive KPI rollups and scheduled reporting
- Budget/liability tracking tied to delivery status

Those are out of scope for a public demo by design.
