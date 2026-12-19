# Patterns in detail

Pseudo-code is invented and generic. `local` is your app's database. `odoo` is a client for Odoo's API.

## 1. System of record per field

**Problem.** Both sides edit the same product. A sync that copies in both directions makes the last writer win. Edits vanish and nobody knows why.

**Rule.** Write a table, one row per field:

| Field | Owner | Sync direction |
|---|---|---|
| Product name, description | Odoo | Odoo to local |
| Base price | Odoo | Odoo to local |
| Customer-specific price | local | none |
| Stock on hand | both (merge, pattern 3) | merge |
| Reserved stock | local | none |
| Order, payment | local | local to Odoo, only if you chose to |

The sync code for a field the other side owns does not exist. A reviewer can then check the table against the code.

When ownership changes, record the date and the reason in a decision log. A later reader will "fix" an odd rule if the reason is lost.

## 2. Read-only by default

**Problem.** A bug in a write-back job damages the books. You cannot undo a posted invoice or a stock count easily.

**Rule.**

- The first version only reads from Odoo.
- Each kind of write-back has its own switch: `PUSH_ENABLED`, and a list of kinds, for example `PUSH_KINDS=stock`.
- A dry-run mode is the default when write-back is on. Real writes need a second explicit value, for example `PUSH_DRY_RUN=false`. Any other value, including a typo, stays a dry run.
- A dry run logs the exact call it would make, with its arguments. It makes no write.
- Set a limit per run (for example, at most 50 writes). A bad rule then does bounded harm.

```
if not config.push_enabled: return
dry = config.push_dry_run != "false"
for change in pending_changes()[:config.push_limit]:
    if dry: log("would write", change)
    else:   odoo.write(change)
```

## 3. Stock: merge changes, never copy totals

**Problem.** The sync sets local on-hand to Odoo's number. Meanwhile your app dispatched 5 units that Odoo does not know about yet. The copy brings them back. You oversell.

**Rule.**

- Store, per product, the last quantity you saw from Odoo (`last_odoo_qty`).
- Each run: `delta = odoo_qty_now - last_odoo_qty`. Apply only `delta` to local on-hand, as a movement with a reason ("Odoo sync") and no person. Then save `last_odoo_qty = odoo_qty_now`.
- First run for a product (no `last_odoo_qty`): decide on purpose. Either take Odoo's number as the start, or start the delta at zero. Do not guess.
- Never read, write or reset local reservations. Reservations are a local fact that Odoo cannot see.
- Do the delta and the save in one local transaction.
- Corrections and counts are entered on one side only. Pick the side and tell staff.

See `examples/stock-delta-merge.md`.

## 4. One run at a time, and safe resume

**Problem.** A scheduler on two machines starts a run on each. Or a run times out and the next starts while it still works. Both write.

**Rule.** Use a lease in the database:

- A table `job_lease(name primary key, holder, expires_at)`.
- Acquire: one atomic statement that inserts the row, or updates it only if `expires_at < now()`. If zero rows change, someone else holds it: exit quietly.
- Renew the lease before each unit of work (each record, each page). Give it a short expiry (a few minutes) so a dead run frees itself.
- Release it at the end, in a `finally` block.
- Every host uses the same table. Do not use a file lock or an in-memory flag.

**Resume after a crash.** A write to Odoo can succeed while your process dies before it records success. To make the next run safe:

1. Write the pending value locally first (`pending_qty = 42`).
2. Call Odoo.
3. On success, clear `pending_qty` and save the new `last_odoo_qty`.
4. At the start of each run, settle any row that has `pending_qty` set before you do anything else. Read Odoo's current value and decide: done, or retry.

If a run is switched off while a write is unconfirmed, fail loudly. Do not skip silently.

See `examples/run-lease.md`.

## 5. Bind to one Odoo database

**Problem.** Odoo ids are only unique inside one database. A test copy has the same ids as production, with different records. Point a production app at a test copy, and you store wrong ids on real rows. A later correct run then writes to the wrong records.

**Rule.**

- Store the Odoo database name (and the URL host) in a local settings row on the first successful run. This is the binding.
- At the start of every run and every other Odoo job, compare the configured database to the stored one. If they differ, stop with a clear error.
- Provide an explicit, manual command to bind (first time) and to rebind (moving a test environment to a new copy). Never rebind automatically.
- Send the database name in each request, when the API allows it, so a wrong URL fails.

## 6. Match records: stored Odoo id first

**Problem.** Matching by name creates duplicates after a rename. Matching by barcode takes over the wrong record.

**Rule.** Order of matching:

1. The stored Odoo id (`odoo_id`). If found, this is the record, even if other fields changed.
2. A stable key, in your chosen order: for example barcode, then SKU. Never name.
3. Otherwise, create a new local record.

A fallback match must never take a local record that already has a different Odoo id. That is a conflict (pattern 7).

## 7. Identity conflicts: skip, log, notify

**Problem.** Odoo gives record A a barcode that your app holds on record B. A sync that "fixes" it moves the barcode, or clears it, or lets the newest win. Orders and scans then point at the wrong item.

**Rule.** On any identity conflict:

- **Skip** that record for this run. Other records go on.
- **Log an error** with both records and the clashing value.
- **Notify a person** who can decide (once per conflict, not every run).
- **Do not** choose a winner. **Do not** move, clear or merge a value.
- Leave the record out of write-back too.
- The conflict clears when a person fixes one side. The next run picks it up.

Conflict kinds to detect: the same barcode on two records; a SKU that clashes; an Odoo id already linked to another local record; two Odoo records that would become the same local record.

See `examples/conflict-flagging.md`.

## 8. Prices

**Problem.** An error in Odoo (a missing zero, a test edit) cuts a price. The sync passes it to the shop, and you sell at a loss.

**Rule.**

- A drop larger than a set percentage, or below cost, does not apply. Store it as a hold. A person approves or rejects it.
- Apply a held change only on approval. If the next run sees a different new price, replace the hold.
- Raises and small drops apply.
- A price that is specific to one customer or one variant tier is never lowered by sync. Tell staff when the new base price falls below it. Do not change it.
- Tell staff about every tier that a base price cut lowers.
- If Odoo owns the base price and staff edit it in your app, write Odoo first and keep nothing Odoo refused.

## 9. Archived or deleted records

**Problem.** Odoo archives a product. A sync that deletes the local copy breaks old orders and reports that point at it.

**Rule.**

- Read archived records too (`active_test: false` in the context, or a domain on `active`).
- Mark the local record (`odoo_archived_at`). Hide it from customers. Let staff still see it.
- Never delete a local record for something that vanished from Odoo. A record deleted in Odoo is treated like an archived one.
- If it returns, clear the mark.

## 10. Paging, rate limits, retries, timeouts, idempotency, logs

- **Paging.** Use `search_read` with `limit` and `offset`, ordered by `id`. For big or changing sets, page by id cursor instead: `domain + [('id', '>', last_id)]`, `order='id'`. Offsets skip or repeat rows when data changes during the run.
- **Fields.** Ask only for the fields you need.
- **Rate limits.** Keep a small, fixed concurrency (one or two calls at a time). Pause when you get a 429 or a rate error.
- **Retries.** Retry network errors, timeouts and 5xx with exponential backoff and jitter (1 s, 2 s, 4 s, up to a cap and a count). Do not retry validation errors or 4xx other than 429.
- **Timeouts.** Set one on every call (for example 30 s), including reading the body.
- **Idempotent writes.** Give each write a stable key you store (a local number, set as a reference field in Odoo). Before you create, search for that reference. A retry then finds the record instead of making a second one.
- **Several calls per task.** Each API call is its own transaction in Odoo. If a task needs three calls and the second fails, the first stays. Write tasks as resumable steps.
- **Credentials.** Environment variables only (`odoo-api-basics.md`).
- **Logs.** One summary per run: start, end, counts created, updated, skipped, held, conflicted, errors, dry-run or real. Never log keys or full customer data.

## 11. Testing

- Test against a **copy** of the Odoo database first, never production. Bind it (pattern 5) so it cannot reach production data by mistake.
- Run the **dry run** first. It prints what would change: counts and a sample, per kind. Read it. A surprise (thousands of price changes, many archived records) means a bug or a bad assumption.
- Rehearse the failure cases: kill the run between the pending write and the Odoo call; start two runs at once; give a duplicate barcode; archive a product; cut a price by 60%.
- Keep a test that calls the sync twice and checks the second changes nothing.
