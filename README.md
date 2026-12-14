# HomeCare360 ticket board (prototype)

A clickable prototype of the repair ticket workflow. Open `index.html` in a browser.
Sample data only. It is saved in your own browser and nothing is sent.

## Flow

A call comes in, a ticket is created with the complaint form, and the chosen path decides the stages.

| Path | Stages |
|---|---|
| Subcontractor quote needed | New, Evaluation, Subcontractor Quote, Client Approval, Scheduling, Work, Completion Check, Billing, Closed |
| Internal team (no quote) | New, Evaluation, Scheduling, Work, Completion Check, Closed |
| Internal quote | New, Evaluation, Internal Quote, Client Approval, Scheduling, Work, Completion Check, Billing, Closed |

## Rules

- A quote stage needs a price before moving on.
- Client Approval needs a recorded yes. A "no" lets you close the ticket.
- Scheduling needs a person and a date (New York time).
- Completion Check needs a confirmation.

## Matching the repair statuses

| Prototype stage | Status |
|---|---|
| New, Evaluation | new |
| Subcontractor Quote, Internal Quote | quoting |
| Client Approval | quoted |
| Scheduling to Billing | approved |
| Closed | done (or declined) |

## Open questions

1. Can an emergency start work before the client approves the price?
2. Should the owner approve every quote before the client sees it?
3. What is free under the plan or builder warranty, and what is billed?
4. Who besides the owner can create and move tickets?

## Board functions

Kanban, List, Activities and Calendar views, stage totals, quick ticket, activities, responsible person, observers, comments, call and email links, search and filters, and simple automation rules that add an activity when a ticket enters a stage.
