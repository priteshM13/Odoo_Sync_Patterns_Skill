# Design-review checklist

Answer each item with yes, no or not applicable. Every "no" needs a reason or a fix.

## Ownership

- [ ] Every synced field has a written owner.
- [ ] No code path writes a field the other side owns.
- [ ] Each change of ownership has a dated reason in a decision log.

## Writes

- [ ] The first version only reads from Odoo.
- [ ] Each write-back kind has its own switch, off by default.
- [ ] Dry run is the default. Real writes need an exact second value.
- [ ] Each run has a write limit.
- [ ] Each write has a stored idempotency key, and a retry searches for it first.

## Stock

- [ ] The sync stores the last Odoo quantity it saw.
- [ ] It applies only the difference, as a movement with a reason.
- [ ] It never reads, writes or resets local reservations.
- [ ] Delta and saved quantity change in one transaction.
- [ ] The first-run rule is written down.

## Runs

- [ ] A lease row with expiry, shared by all hosts.
- [ ] The lease is renewed during the run and released in `finally`.
- [ ] A pending value is written before each remote write.
- [ ] The next run settles pending values first.
- [ ] A run that stops with an unconfirmed write fails loudly.

## Identity

- [ ] The local database is bound to one Odoo database, and each job checks it.
- [ ] Binding and rebinding are manual commands.
- [ ] Matching order: stored Odoo id, then a stable key, never name.
- [ ] A fallback match never takes a record linked to another Odoo id.
- [ ] Each conflict kind: skip, log, notify once, no winner, no move or clear.

## Prices

- [ ] Large drops and below-cost prices wait for approval.
- [ ] A customer-specific price is never lowered by sync.
- [ ] Staff see which tiers a cut lowered.

## Records

- [ ] Archived records are read and marked, not deleted.
- [ ] Records deleted in Odoo are treated as archived.
- [ ] A returning record clears the mark.

## Reliability

- [ ] Paging by `limit` with `order='id'`, or an id cursor.
- [ ] A timeout on every call.
- [ ] Backoff and jitter for retries, with a count limit.
- [ ] Low concurrency. A pause on 429.
- [ ] A summary log per run, without secrets.
- [ ] Keys come from environment variables. None in the code or the repository.

## Testing

- [ ] A copy of the Odoo database was used first.
- [ ] A dry-run report was read before the first real run.
- [ ] Tests cover: crash between steps, two runs at once, duplicate barcode, archive, big price cut, second run changes nothing.
