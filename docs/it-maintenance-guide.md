# Support Ticket System — IT & Maintenance Guide

## Overview

Tickets raised through the Support Ticket form arrive automatically in your team's Teams channel and as a task on the Planner board — there's nothing you need to do to receive them.

## Where Your Tickets Appear

| Department | Teams Channel | Planner Bucket |
|---|---|---|
| **IT** | IT Ticket | IT |
| **Maintenance** | Maintenance Ticket | Maintenance |

Every new ticket posts to both places automatically and at the same time.

## Reading a Ticket Card

Each new ticket posts as a card in your channel, formatted like this:

```
🎫 NEW TICKET — TKT-20260620-39eba2
👤 Submitted by: Jane Doe
📧 Email: jane.doe@maersk.com
📌 Title: Printer not printing — 2nd floor
🚨 Priority: Important
📝 Description: Printer has been jamming since this morning, tried restarting it twice.
📍 Station ID: PR-204
📷 View photo
```

| Line | What it's for |
|---|---|
| **Ticket ID** | Unique reference for this ticket. Use it in replies, in Planner, and in any follow-up with the requester. |
| **Submitted by / Email** | Who raised it and how to reach them directly. |
| **Title / Description** | What the issue is, in the requester's own words. |
| **Priority** | The requester's own assessment of urgency — a useful starting point, but use your judgement. |
| **Station ID** | The affected location, machine, or station — usually the fastest way to locate the issue. |
| **Photo link** | A clickable link to a photo, if one was attached. "No photo attached" is normal — the upload is optional. |

## Responding to the Requester

Email the requester directly using the address on the card, and reference the Ticket ID in your subject line to keep things traceable.

## Working the Ticket in Planner

- Each task's title starts with the Ticket ID in brackets, followed by the ticket's title — e.g. `[TKT-20260620-39eba2] Printer not printing — 2nd floor`.
- The task carries the same priority the requester selected on the form.
- New tasks can take a moment to appear, and the Planner board doesn't always refresh itself live — refresh the page if you don't see a task you're expecting.

### Marking a Ticket Complete

Set the task's progress to Completed in Planner once the issue is resolved. Dedicated "Completed" and "Archive" buckets already exist on the board for future use — automatic sorting into them is planned but not active yet (see the main repo `README.md` Roadmap), so for now, marking a task Completed is all that's required.

## Tips & Best Practices

- Treat the Ticket ID as the case reference in any conversation about the issue.
- If the description is unclear, reply to the requester directly rather than guessing.
- If a ticket looks like it was routed to the wrong team, you can simply pick it up and resolve it, or loop in the other team — there's no formal reassignment step yet.

## Frequently Asked Questions

**A ticket card says "No photo attached." Is something broken?**
No — the photo upload is optional for the requester.

**The Planner task is missing a description — where's the rest of the detail?**
The full description lives on the Teams card. The Planner task currently carries the title and priority only, by design.

**How do I check the status of an older ticket?**
Scroll back in the Teams channel for the original card, or find the matching task on the Planner board using the Ticket ID in its title.

**Who do I contact if the form or flow itself seems broken (not an individual ticket)?**
Contact [add name / email / Teams channel here].

---
*Questions about this guide or the ticketing tool itself? Contact [add name / email / Teams channel here].*
