# Architecture

This document walks through both flows action-by-action: the ticket intake/routing flow (live), and the bucket-archiving flow (designed, not yet finished).

## Flow 1: Ticket Intake & Routing

**Trigger:** Microsoft Forms — `When a new response is submitted`, scoped to the Support Ticket form. This trigger fires independently on every submission, with no limit on how many times it can fire or how many people can trigger it concurrently — the property that makes the whole system reusable without any manual intervention.

**Steps, in order:**

1. **Get response details** (Microsoft Forms) — pulls the actual answers (Title, Department, Priority, Description, Station ID, Upload File) out of the response the trigger fired for.
2. **Get user profile (V2)** (Office 365 Users) — input: the requester's email (`Responder's Email`, from step 1). Output used: `Display Name`, for a human-readable "Submitted by" line instead of just an email address.
3. **Generate Ticket ID** (Compose) — builds `TKT-YYYYMMDD-XXXXXX` once, shared by everything downstream. See `expressions-reference.md`.
4. **Parse JSON** (Data Operations) — turns the Upload File question's raw response (a string describing any uploaded file) into a structured array Power Automate can read. Wrapped in a null/empty-safe expression — see `expressions-reference.md` for why this step originally broke every ticket with no photo attached.
5. **Build photo link** (Compose) — produces either a markdown-style clickable link to the uploaded file, or the literal text "No photo attached," depending on whether anything was uploaded.
6. **Condition** — `Department starts with "IT"`. `starts with` is required, not `is equal to`, because the form's Department options carry descriptive text (`"IT e.g. Computer, Network..."`) rather than the bare word.

**If yes (IT) / If no (Maintenance) — identical structure, different targets:**

7. **Post card in a chat or channel** (Teams) — posts the Adaptive Card (see `adaptive-cards/`) to the IT Ticket or Maintenance Ticket channel.
8. **Create a task** (Planner) — creates a task in the matching bucket (IT or Maintenance), with title `[TicketID] Title` and Priority mapped from the form's Priority answer.
9. **Send an email (V2)** (Outlook) — sends a confirmation to the requester's email, referencing the Ticket ID, Title, Priority, and Station ID.

## Flow 2: Bucket Maintenance (designed, not yet live)

There is **no event trigger** in the Planner connector for "a task was marked complete" or "a task was moved between buckets" — this was confirmed directly against the connector's available triggers rather than assumed. Because of that, this flow has to run on a schedule and actively check task state, rather than reacting instantly the way Flow 1 does.

**Trigger:** Recurrence — once daily.

**Planned steps:**

1. **List buckets** — one-time lookup to record each bucket's distinct Bucket ID (every bucket in a plan shares the same Plan ID, so this has to be read per-bucket, not assumed).
2. **List tasks** — returns every task across the whole plan, with no built-in bucket filter; bucket scoping has to happen client-side, via a Filter array step.
3. **Filter array → Apply to each → Get a task → Update a task (V2)** (×2, one per department): for tasks sitting in the **IT** / **Maintenance** bucket with `percentComplete` equal to 100, move them into **IT - Completed** / **Maintenance - Completed**. `Get a task` is called immediately before `Update a task (V2)` inside the loop specifically to fetch a fresh ETag for each task, since Planner's update operation requires the task's current ETag to avoid silently overwriting a more recent change made by someone else.
4. **Filter array → Apply to each → Get a task → Update a task (V2)** (×2 again): for tasks sitting in **IT - Completed** / **Maintenance - Completed** whose `completedDateTime` is more than 7 days in the past, move them into **IT - Archive** / **Maintenance - Archive**.

This is the one piece of the system still in progress — everything else described in this repository is live and tested.
