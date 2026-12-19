---
name: odoo-sync-patterns
description: "Use when you design, build or review an external app (a web shop, a customer portal, a dashboard) that reads data from Odoo through its external API (JSON-RPC, XML-RPC or JSON-2) and keeps a local copy of it. Covers who owns each field, read-only defaults and dry runs, merging stock instead of copying it, one run at a time, resuming after a crash, binding to one Odoo database, matching records and identity conflicts, price-drop approval, archived records, paging, retries and testing on a copy. Not for writing Odoo modules or for Odoo's own UI."
license: MIT
metadata:
  version: 0.1.0
---

# Odoo sync patterns

You build an app that keeps a local copy of Odoo data. The app has its own users, orders and stock movements. Odoo has its own. A sync that copies one side over the other will, sooner or later, destroy data. These patterns prevent that.

They come from real sync work. All examples here are invented and generic.

## When to use this skill

- You start a new sync from Odoo into your app, or add write-back to Odoo.
- You review a sync design or a sync pull request.
- A sync overwrote data, duplicated records or ran twice at once, and you need to fix it.

## The patterns

Each pattern has a problem, a rule and an example. `references/patterns.md` has the full detail.

1. **System of record per field.** Decide for each field who owns it. The sync never writes a field the other side owns.
2. **Read-only by default.** Write-back to Odoo sits behind an explicit switch and a dry-run mode. Both are off by default.
3. **Stock: merge, never copy.** Apply only the change since the last run. Never touch local reservations.
4. **One run at a time.** A lease row with an expiry, shared by every host. Write the pending value before the remote call, so a crash is safe to resume.
5. **Bind to one Odoo database.** Store its identity. Refuse to run against another.
6. **Match by stored Odoo id first**, then by a stable key.
7. **Identity conflicts: skip, log, notify.** Never pick a winner. Never move or clear a value.
8. **Big price drops wait for a person.** Never lower a customer-specific price by sync.
9. **Archived or deleted in Odoo: hide locally.** Do not delete.
10. **Paging, rate limits, retries, timeouts, idempotent writes, run logs.**
11. **Test on a copy**, and read a dry-run report before the first real run.

## Workflow

1. List the fields you sync. For each, write the owner (Odoo or your app) in a table.
2. Decide what the sync may write: local copy only, or Odoo too. Start with local only.
3. Walk through `references/checklist.md` against the design.
4. Read `references/odoo-api-basics.md` if you have not called the API before.
5. Build the dry run first. It prints what would change and changes nothing.
6. Run it against a copy of the Odoo database. Read the report. Then run for real.

## Output format

When you review a design, give a list of findings. Each has: the pattern, what is wrong or missing, and the smallest fix. Put data-loss risks first. When you write code, include the dry-run path.

## Examples

- `examples/stock-delta-merge.md`: apply Odoo's stock change without overwriting local movements.
- `examples/run-lease.md`: one run at a time, with resume.
- `examples/conflict-flagging.md`: skip a record on an identity conflict and tell a person.

## Sources

Odoo external API: https://www.odoo.com/documentation/19.0/developer/reference/external_api.html (see `references/odoo-api-basics.md`). This skill is independent and is not affiliated with Odoo S.A.
