# Odoo Sync Patterns Skill

An agent skill for apps that read data from Odoo and keep a local copy. It gives you the rules that stop a sync from losing data.

You might build a web shop, a customer portal or a dashboard. It reads products, prices and stock from Odoo through the external API (JSON-RPC, XML-RPC or JSON-2). Your app also has data of its own: orders, reservations, customer prices. A sync that just copies Odoo over your data will break things. This skill shows how to avoid that.

This project is independent. It is not affiliated with or endorsed by Odoo S.A.

## Who it is for

- Developers who build an app next to Odoo.
- AI agents that write or review such a sync.

## What it covers

- Who owns each field, and what the sync may write.
- Read-only by default, with a dry-run mode for any write-back.
- Stock: merge changes, never copy totals.
- One run at a time, and safe resume after a crash.
- Bind your app to one Odoo database.
- Match records, and handle identity conflicts without picking a winner.
- Price drops that wait for approval.
- Archived and deleted records.
- Paging, retries, timeouts, idempotent writes and logs.
- Testing on a copy of the Odoo database.

## Install

### With npx skills

```bash
npx skills add priteshM13/Odoo_Sync_Patterns_Skill
```

Update later with `npx skills update`.

### As a Claude Code plugin

```
/plugin marketplace add priteshM13/Odoo_Sync_Patterns_Skill
/plugin install odoo-sync-patterns@odoo-sync-patterns-skill
```

### By cloning

```bash
git clone https://github.com/priteshM13/Odoo_Sync_Patterns_Skill
cp -r Odoo_Sync_Patterns_Skill/skills/odoo-sync-patterns ~/.claude/skills/
```

## Use it

Ask in your own words. For example:

- "Design a sync of products and stock from Odoo into my shop."
- "Review this sync job for data-loss risks."
- "Our sync overwrote stock. How do I fix the design?"

You get findings ordered by risk. Each one names the pattern and the smallest fix.

## What is in this repository

| Path | What it holds |
|---|---|
| `skills/odoo-sync-patterns/SKILL.md` | The skill: the patterns in short, and the workflow |
| `skills/odoo-sync-patterns/references/patterns.md` | Each pattern in full: problem, rule, example |
| `skills/odoo-sync-patterns/references/checklist.md` | A design-review checklist |
| `skills/odoo-sync-patterns/references/odoo-api-basics.md` | Authenticate, `execute_kw`, `search_read`, domains, API keys |
| `skills/odoo-sync-patterns/examples/` | Short pseudo-code: stock delta merge, run lease, conflict flagging |

## Licence

MIT. See [LICENSE](LICENSE).

## Contribute

Open an issue or a pull request. Please:

- keep examples generic and invented
- say which Odoo version a rule applies to
- add a source when you state a fact about the Odoo API
