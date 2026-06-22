# Expressions Reference

Every non-trivial Power Automate expression used in this project, with what it does and why it's written the way it is.

---

### Generate a human-readable ticket ID

Used once, in a `Compose` action, before the department branch splits.

```
concat('TKT-', formatDateTime(utcNow(), 'yyyyMMdd'), '-', substring(guid(), 0, 6))
```

Produces something like `TKT-20260620-39eba2`. The date portion makes tickets easy to scan chronologically; the 6-character random suffix keeps same-day tickets unique without needing a counter or external storage.

---

### Safely parse an optional file upload

Used as the **Content** input of a `Parse JSON` action, reading the form's Upload File question from `Get response details`.

```
if(empty(outputs('Get_response_details')?['body/<question-id>']), '[]', outputs('Get_response_details')?['body/<question-id>'])
```

**Why not `coalesce()`?** `coalesce()` only replaces a value if it is true `null`. When no file is uploaded, Microsoft Forms returns an **empty string** (`""`) for that question — not null, and not an empty array. An empty string is a valid, non-null value as far as `coalesce()` is concerned, so it passes straight through, and `Parse JSON` then fails trying to parse `""` as JSON. `empty()` catches both null *and* empty string, which is what's actually needed here. This single distinction was responsible for every ticket with no photo attached silently failing end-to-end, since this step sits upstream of the department branch.

---

### Build a clickable photo link, or a graceful fallback

Used in a `Compose` action, immediately after the `Parse JSON` step above.

```
if(greater(length(body('Parse_JSON')), 0), concat('[View photo](', first(body('Parse_JSON'))?['link'], ')'), 'No photo attached')
```

`first()` on an empty array returns `null` rather than erroring (confirmed against Microsoft's own expression documentation), so this is safe to evaluate even when nothing was uploaded — it just falls through to the literal "No photo attached" text. When something *was* uploaded, it reuses the file's own shareable link rather than downloading and re-hosting the file content, which avoids a much more failure-prone path for no real benefit in this use case.

---

### Department routing condition

Configured as a `Condition` action, not written as a raw expression, but worth documenting the *why*:

```
Department  starts with  IT
```

**Not** `is equal to`. The form's Department options are written with descriptive examples baked into the option text itself (`"IT e.g. Computer, Network, AFT-x, YubiKey, Scanner, Printer Issues"`), so an exact-match comparison against the bare word `"IT"` never succeeds — every ticket would silently fall into the `else` branch regardless of what was actually selected. `starts with` only needs the option to *begin* with the department name, which holds true regardless of how the rest of the label is worded.

---

### Bucket-filtering for archiving (planned)

Used inside a `Filter array` action, in advanced/expression mode, as part of the not-yet-finished bucket maintenance flow:

```
@and(equals(item()?['bucketId'], '<BUCKET_ID>'), equals(item()?['percentComplete'], 100))
```

Narrows the full plan-wide task list down to just the tasks sitting in one specific bucket that are also 100% complete. Because `List tasks` has no built-in per-bucket filter, this comparison has to happen client-side against every task in the plan.

---

### Archive-after-7-days condition (planned)

```
less(item()?['completedDateTime'], addDays(utcNow(), -7))
```

True once a task's completion date is more than 7 days in the past. Date strings in this format compare correctly with `less()` directly, without needing to convert them to numeric ticks first.
