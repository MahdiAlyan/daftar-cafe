# Daftar Cafe / دفتر القهوة

The server behind a coffee shop's phone app: products, sales, purchases, expenses, stock and reports, for one owner. Built with Django and Django REST Framework.

## What it does

- **Sales** keep the price and cost of each product as they were at that moment, so a later price change doesn't rewrite old profit.
- **Cancelled sales** stay in the records. They leave the reports, and their stock comes back.
- **Purchases** by the carton or box are turned into a cost per piece, and added to stock.
- **Stock** is a list of movements: sold, bought, damaged, corrected by hand.
- **Reports** show revenue, cost, expenses and net profit for any dates, with CSV files for sales, purchases and expenses.

Money is stored in whole cents. Prices always come from the server, never from the app.

## Run it

You need Python 3.12 or newer.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py create_owner --username owner
python manage.py runserver
```

The API is at `http://127.0.0.1:8000/api/`, and its documentation at `/api/docs/`.

## Try it

Sign in, and use the token you get in the next calls:

```bash
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username": "owner", "password": "your password"}'
```

Add a coffee that sells for $2.00 and costs $0.60:

```bash
curl -X POST http://127.0.0.1:8000/api/products/ \
  -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Espresso", "category": 3, "selling_unit": "cup", "selling_price_cents": 200, "cost_per_unit_cents": 60}'
```

Sell two, using the `id` from the answer:

```bash
curl -X POST http://127.0.0.1:8000/api/sales/ \
  -H "Authorization: Token $TOKEN" -H "Content-Type: application/json" \
  -d '{"items": [{"product_id": 1, "quantity": "2"}]}'
```

`GET /api/reports/summary/` now shows 400 cents of revenue and 280 of profit.

## Tests

```bash
pytest
```

## How it's built

| Folder | What's in it |
|---|---|
| `apps/` | One Django app per subject: accounts, catalog, sales, purchases, expenses, stock, reports, shop settings |
| `common/` | Money rounding, date ranges, errors and paging |
| `config/` | Settings and addresses |
| `tests/` | The tests |

It runs on SQLite, which is enough for one shop. `python manage.py backup_db` makes a safe copy while the server is running.

More to read:

- [Specification](docs/specification.md): every table, address and rule
- [Decisions](DECISIONS.md): where the code differs from the specification, and why
- [Deployment](DEPLOYMENT.md): running it on PythonAnywhere
- [Connecting the phone app](BACKEND_INTEGRATION.md)
