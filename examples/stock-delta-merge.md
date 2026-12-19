# Example: stock delta merge

Goal: bring Odoo's stock changes into the local copy without overwriting local movements.

Local table `stock(product_id, on_hand, reserved, last_odoo_qty, pending_qty)`.

```
function merge_stock(product):
    odoo_qty = odoo.read_stock(product.odoo_id)          # a number

    if product.last_odoo_qty is NULL:
        # first run: a written decision. Here: Odoo's number is the start.
        delta = odoo_qty - product.on_hand
    else:
        delta = odoo_qty - product.last_odoo_qty         # what changed in Odoo

    if delta == 0 and product.last_odoo_qty is not NULL:
        return

    in one local transaction:
        add_movement(product, delta, reason="Odoo sync", person=None)
        product.on_hand += delta
        product.last_odoo_qty = odoo_qty
        # product.reserved is not read or changed
```

## Why it works

| Step | Odoo | last_odoo_qty | local on_hand |
|---|---|---|---|
| Start | 100 | 100 | 100 |
| Local dispatch of 5 | 100 | 100 | 95 |
| Run: delta = 100 - 100 = 0 | 100 | 100 | **95** (a copy would give 100) |
| Odoo receives 20 | 120 | 100 | 95 |
| Run: delta = 120 - 100 = 20 | 120 | 120 | **115** |

A copy of the total would have brought back the 5 dispatched units both times.

## Test

- Start 100/100/100. Dispatch 5 locally. Run twice. Expect on_hand 95 and no second movement.
- Odoo goes to 120. Run. Expect on_hand 115, one movement of +20.
- Reserved stays untouched in every case.
