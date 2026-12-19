# Example: flag an identity conflict

Odoo record 900 has barcode `4006381333931`. Local product B already holds that barcode and is linked to Odoo record 777.

```
function sync_product(o):                        # o = one record from Odoo
    local = find_by_odoo_id(o.id)
    if local is NULL:
        by_barcode = find_by_barcode(o.barcode)
        if by_barcode is not NULL and by_barcode.odoo_id not in (NULL, o.id):
            return flag_conflict("barcode", o, by_barcode)   # skip this record
        local = by_barcode                                    # may still be NULL: create
    else if o.barcode and holder_of(o.barcode) not in (NULL, local):
        return flag_conflict("barcode", o, holder_of(o.barcode))

    upsert(local, o)

function flag_conflict(kind, o, other):
    run.errors += 1
    log.error("identity conflict", kind=kind, odoo_id=o.id,
              value=o.barcode, local_record=other.id)
    notify_once(key=(kind, o.id, other.id),
                text="Barcode %s is on Odoo record %d and on local product %d. Fix one side." % (...))
    mark_skipped(o.id)        # also keep it out of any write-back
    return
```

## What it does not do

- It does not move the barcode to the new record.
- It does not clear the barcode on either record.
- It does not choose which record is right.

`notify_once` stores the key, so the person gets one message, not one per run. When a person fixes one side, the next run finds no conflict and syncs the record.

## Test

- Two records, one barcode: the second is skipped, one error logged, one notice sent.
- Run again: no second notice.
- Fix the barcode in Odoo: the next run syncs the record.
