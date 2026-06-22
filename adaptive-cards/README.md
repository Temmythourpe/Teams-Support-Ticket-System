# Adaptive Card Templates

These are the actual card layouts posted to the IT Ticket and Maintenance Ticket channels — exported as plain Adaptive Card JSON so they can be previewed or reused outside of Power Automate (e.g. in the [Adaptive Cards Designer](https://adaptivecards.io/designer/)).

The only difference between the two files is the header `style` (`accent` / blue for IT, `warning` / amber for Maintenance) and icon, so the two channels are visually distinguishable at a glance.

## Placeholder tokens

Inside Power Automate, each `{{PLACEHOLDER}}` below is replaced with real dynamic content. They're left as plain text placeholders here since the underlying Power Automate expression syntax (`@{...}` tokens tied to specific action names) only resolves inside an actual running flow.

| Placeholder | Source |
|---|---|
| `{{TICKET_ID}}` | Output of the "Generate Ticket ID" Compose action |
| `{{NAME}}` | "Display Name" — Office 365 Users → Get user profile (V2) |
| `{{EMAIL}}` | "Responder's Email" — Microsoft Forms → Get response details |
| `{{TITLE}}` | "Title" — Get response details |
| `{{PRIORITY}}` | "Priority" — Get response details |
| `{{DESCRIPTION}}` | "Description" — Get response details |
| `{{STATION_ID}}` | "Station ID" — Get response details |
| `{{PHOTO_LINK}}` | Output of the "Build photo link" Compose action — either a clickable link, or the literal text "No photo attached" |

See `../docs/expressions-reference.md` for the actual expressions behind the Ticket ID and photo link values.
