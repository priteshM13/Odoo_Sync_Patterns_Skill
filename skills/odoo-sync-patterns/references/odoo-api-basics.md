# Odoo external API basics

Official documentation: https://www.odoo.com/documentation/19.0/developer/reference/external_api.html

Check it for your Odoo version. The API changes between versions. Newer versions add a JSON-2 endpoint and plan to remove the older XML-RPC and JSON-RPC endpoints (`/xmlrpc/2`, `/jsonrpc`). Check the removal date for your version in the official documentation, and re-test before each Odoo upgrade. The ideas below hold in all of them.

## Credentials

- Create an API key for a dedicated Odoo user. Do not use a person's password.
- Give that user the fewest rights that work. A read-only sync needs read access to the models it reads.
- Keep the key in an environment variable (`ODOO_URL`, `ODOO_DB`, `ODOO_USER`, `ODOO_API_KEY`). Never put it in code, in a committed file or in a log.
- Some keys expire. Note the expiry date. An expired key stops the sync, so alert on authentication failures.
- Use `https://` only.

## Authenticate (XML-RPC / JSON-RPC style)

```python
import os, xmlrpc.client
url, db = os.environ["ODOO_URL"], os.environ["ODOO_DB"]
user, key = os.environ["ODOO_USER"], os.environ["ODOO_API_KEY"]

common = xmlrpc.client.ServerProxy(f"{url}/xmlrpc/2/common")
uid = common.authenticate(db, user, key, {})   # False means bad credentials
models = xmlrpc.client.ServerProxy(f"{url}/xmlrpc/2/object")
```

## execute_kw

Every model call goes through `execute_kw(db, uid, key, model, method, args, kwargs)`.

```python
ids = models.execute_kw(db, uid, key, "product.template", "search",
                        [[["sale_ok", "=", True]]], {"limit": 100})
```

## search_read

```python
rows = models.execute_kw(db, uid, key, "product.template", "search_read",
    [[["sale_ok", "=", True]]],
    {"fields": ["name", "list_price", "barcode"],
     "limit": 200, "offset": 0, "order": "id"})
```

- `fields`: ask for what you need.
- `limit`, `offset`: paging. Prefer an id cursor for changing data: add `["id", ">", last_id]` to the domain.
- `order`: always set it, or pages are not stable.
- `context`: `{"active_test": False}` also returns archived records.

Other useful methods: `read`, `search_count`, `fields_get` (list a model's fields and types), `create`, `write`, `unlink`. Prefer archiving (`write` with `active=False`) to `unlink` when you write.

## Domain syntax

A domain is a list of conditions. Each is `[field, operator, value]`. Conditions combine with AND by default. Use prefix operators `"|"` (or), `"&"` (and), `"!"` (not).

```python
[["sale_ok", "=", True], ["list_price", ">", 0]]                      # a AND b
["|", ["barcode", "=", "123"], ["default_code", "=", "SKU-1"]]         # a OR b
[["write_date", ">", "2026-01-01 00:00:00"]]                           # changed since
[["categ_id", "in", [4, 5]]]
[["name", "ilike", "cola"]]                                            # contains, any case
```

Operators include `=`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`, `like`, `ilike`.

Use `write_date` as a hint for "changed since", but do not trust it alone. Keep a periodic full pass.

## Many2one fields

A many2one field returns `[id, "display name"]`, or `False` when empty. A false value for a text field is also `False`, not an empty string. Convert on read.

## Errors

- Wrong credentials: `authenticate` returns `False`, or a fault with access denied.
- Missing rights: an access error naming the model.
- Business errors: a fault with a message. The message is often for a user, not a program. Log it whole.
- Each call is one database transaction in Odoo. Calls cannot be chained into one.
- Odoo refuses remote calls to methods whose names start with `_`.

## Online and hosted notes

- On Odoo Online, the external API may need a plan that includes it. Check your subscription.
- The database name is often the subdomain. Confirm it with your administrator.
- Odoo Online upgrades on Odoo's schedule. Re-check field and method names before each upgrade.
