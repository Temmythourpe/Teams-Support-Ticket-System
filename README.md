# Teams Support Ticket System

A self-service IT & Maintenance ticketing system built entirely on Microsoft 365 — no tenant admin privileges, no ServiceNow license, no custom app registration. Just Teams, Forms, Power Automate, Planner, and Outlook, wired together into a single, permanently reusable intake form.

## The Problem

A large part of our operation runs on temporary workers who are issued a company email address but have no access to broader company systems — Outlook and Teams are the only tools available to them. That ruled out an enterprise ticketing platform like ServiceNow as a company-wide option from the start.

In the meantime, IT and Maintenance requests were scattered across direct messages, personal emails, and ad hoc Teams chats, with no single record, no automatic routing, and no confirmation that a request had actually been received. Things got missed — not because anyone dropped the ball, but because there was no single place for a request to live.

## The Solution

One permanent Microsoft Forms tab, pinned inside a Teams channel. Anyone can open it and submit a ticket — any number of times, at any time, including several people at once — with no special access beyond being a member of the channel.

Every submission is automatically:

- Assigned a unique, human-readable ticket ID (`TKT-YYYYMMDD-XXXXXX`)
- Routed to the correct department (IT or Maintenance) based on the form's Department field
- Posted as a structured, color-coded Adaptive Card to the matching Teams channel
- Logged as a task on a shared Planner board, in the matching bucket
- Confirmed back to the requester by email, referencing the ticket ID

No admin consent, no premium connectors, no custom app registration — every piece of this runs on standard Microsoft 365 licensing already available to every account in the tenant, including temporary worker accounts.

## Architecture

```mermaid
flowchart TD
    A["Support Ticket form<br/>(pinned in Teams channel)"] --> B[Worker submits a ticket]
    B --> C["Trigger: When a new response is submitted"]
    C --> D[Get response details]
    D --> E["Get user profile (V2)<br/>resolve display name"]
    E --> F["Generate Ticket ID<br/>TKT-YYYYMMDD-XXXXXX"]
    F --> G["Parse uploaded photo (if any)"]
    G --> H{Department?}
    H -- IT --> I["Post Adaptive Card → IT Ticket channel"]
    H -- Maintenance --> J["Post Adaptive Card → Maintenance Ticket channel"]
    I --> K["Create Planner task (IT bucket)"]
    J --> L["Create Planner task (Maintenance bucket)"]
    K --> M[Send confirmation email]
    L --> N[Send confirmation email]
```

The Ticket ID, the requester's display name, and the photo link are all generated **once**, *before* the department branch splits — so both branches always reference the exact same values for the same ticket, instead of risking two independently-generated (and potentially mismatched) values.

A second, currently-in-progress flow handles lifecycle management once a ticket is resolved — see [Roadmap](#roadmap) and `docs/architecture.md`.

## Tech Stack

| Component | Role |
|---|---|
| Microsoft Forms | Permanent, reusable ticket intake — no premium license required |
| Power Automate | Orchestration: trigger, routing, identity lookup, ticket ID generation, Planner / Teams / Outlook actions |
| Microsoft Teams | Hosts the form (as a pinned channel tab) and the IT / Maintenance ticket channels |
| Microsoft Planner | Tracks every ticket as a task, bucketed by department |
| Outlook | Sends the requester's confirmation email |
| Office 365 Users connector | Resolves the requester's email address into a display name |

## Repository Structure

```
.
├── README.md
├── docs/
│   ├── architecture.md           — full action-by-action flow breakdown
│   ├── expressions-reference.md  — every Power Automate expression used, explained
│   ├── worker-guide.md           — quick guide for workers submitting tickets
│   └── it-maintenance-guide.md   — guide for the teams receiving tickets
└── adaptive-cards/
    ├── it-ticket-card.json
    ├── maintenance-ticket-card.json
    └── README.md                 — placeholder token reference
```

## Key Technical Challenges & Solutions

**Adaptive Cards aren't reusable by design.** The obvious first approach — "Post an Adaptive Card and wait for a response" — is built for a single responder per flow run, the same mechanism used for approvals. It can't be clicked by an unlimited number of people an unlimited number of times. Redesigned the entire intake around Microsoft Forms + the "When a new response is submitted" trigger instead, which fires fresh on every single submission, indefinitely.

**Department routing silently failed.** The Condition checked `Department is equal to "IT"`, but the form's Department options included descriptive examples (`"IT e.g. Computer, Network, AFT-x..."`), so no submission ever matched exactly — every ticket fell into the else branch regardless of selection. Fixed by switching the operator to `starts with`.

**A "missing" field that wasn't actually missing.** The requester's email (`Responder's Email`) appeared absent from "Get response details," initially suspected to be a tenant policy blocking identity data. It was simply further down the dynamic content list than expected — a reminder to verify thoroughly before concluding something is structurally blocked.

**One Ticket ID, two possible branches.** Needed a single consistent ticket reference across the Teams card, the Planner task, and the email, regardless of which department branch executes. Solved by generating the ID once — a `Compose` action with a `concat` / `formatDateTime` / `guid` expression — *before* the Condition, so both branches read from the same output.

**Empty string vs. null.** Microsoft Forms returns an **empty string**, not null, when an optional file-upload question is left blank. `coalesce()` only catches true null values, so a ticket with no photo attached caused `Parse JSON` to fail trying to parse `""` — silently killing the entire flow run, for every department, since this step ran upstream of the branch split. Fixed by switching to `if(empty(...), '[]', ...)`, since `empty()` correctly catches both null and empty-string cases.

**Surfacing a photo without re-hosting it.** Rather than downloading and re-attaching the uploaded file's binary content — more failure-prone, and unnecessary for the actual goal — the file's existing shareable `link` property is pulled directly from the parsed response and embedded as a markdown-style clickable link inside the Adaptive Card.

**Bucket ID vs. Plan ID.** Every bucket in a Planner plan shares the same Plan ID, so copying the wrong field while configuring buckets makes them all look identical. Each bucket's distinct Bucket ID has to be read individually from a `List buckets` call.

**No native "task completed" trigger.** The Planner connector has no event for "task marked complete" or "task moved buckets" — confirmed against current connector documentation rather than assumed. As a result, the planned archiving automation (see Roadmap) has to run as a scheduled, polling flow rather than an instant, reactive one.

**Every action is standard, non-premium, and admin-free.** Forms, the Teams/Planner/Outlook/Office 365 Users connectors, and adding a Forms tab to a regular channel all run on plain membership-level permissions. That constraint — no tenant admin access — shaped every design decision in this project, and the finished system never required an exception to it.

## Roadmap

- [ ] **Automatic bucket archiving** — move completed tasks into a `Completed` bucket, then into `Archive` after 7 days. Designed but not yet finished; see `docs/architecture.md` for the planned approach (scheduled flow, since no event trigger exists for task completion).
- [ ] **Priority-based card coloring** — currently the Adaptive Card color is department-based only; could be extended to reflect priority as well.
- [ ] Considered and intentionally deferred: surfacing the full ticket description inside the Planner task itself. The team decided the Teams card already serves that purpose well enough, and Planner is used for tracking, not detail.

## Why Not Just ServiceNow?

This was a constraint-driven decision, not a stylistic preference. A meaningful share of the workforce is made up of temporary workers issued a Maersk email account with no access to broader company software — Outlook and Teams are genuinely all they can use. A Teams-native, Forms-based intake works for the entire workforce with zero additional licensing or system access; an enterprise platform like ServiceNow would have excluded that population outright.

---

Built without tenant admin privileges, using only standard Microsoft 365 connectors and licensing already available to every account in the organization.
