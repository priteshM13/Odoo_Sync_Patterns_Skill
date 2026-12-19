# Example: one run at a time, with safe resume

## Lease

Table `job_lease(name text primary key, holder text, expires_at timestamptz)`.

```sql
-- acquire: returns 1 row if we hold the lease, 0 rows if someone else does
INSERT INTO job_lease (name, holder, expires_at)
VALUES ('odoo-sync', :me, now() + interval '5 minutes')
ON CONFLICT (name) DO UPDATE
   SET holder = :me, expires_at = now() + interval '5 minutes'
 WHERE job_lease.expires_at < now() OR job_lease.holder = :me
RETURNING holder;
```

```
function run():
    if not acquire_lease(me): log("another run holds the lease"); return
    try:
        settle_pending()                  # first: finish what a dead run left
        for item in items():
            renew_lease(me)               # extends expires_at
            sync(item)
    finally:
        release_lease(me)
```

If the process dies, the lease expires in five minutes and the next run takes over.

## Write the pending value first

```
function push_stock(product):
    target = product.on_hand
    save(product.pending_qty = target)       # 1. local, durable
    odoo.set_stock(product.odoo_id, target)  # 2. remote
    save(product.pending_qty = NULL,         # 3. only after success
         product.last_odoo_qty = target)

function settle_pending():
    for product in products_with_pending_qty():
        current = odoo.read_stock(product.odoo_id)
        if current == product.pending_qty:
            clear pending, save last_odoo_qty = current     # the write had worked
        else:
            retry push_stock(product)                       # the write had not
```

## Test

- Kill the process between steps 1 and 2. The next run retries.
- Kill it between steps 2 and 3. The next run sees Odoo already holds the value and only clears the mark.
- Start two runs at once. One exits at once.
