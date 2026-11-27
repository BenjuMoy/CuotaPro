# CuotaPro

A desktop student accounting and fee-management application for small educational institutes. Built in Python with ttkbootstrap, Pydantic, SQLite, and Matplotlib — single-user, fully offline, and designed to stay responsive on a low-end laptop while handling roughly 250 students.

Developed independently from requirements analysis through testing, against a real institute's actual workflow. All financial data stays on the machine: no server, no accounts, no telemetry.

`Python 3.11+` · `SQLite` · `ttkbootstrap` · `Pydantic` · `Matplotlib` · `pytest`

**Status:** actively maintained · built as client work · source published under MIT

## Screenshots

![CuotaPro dashboard showing KPIs, teacher distribution, and monthly income trend](docs/screenshots/01-dashboard.png)

<details>
<summary>More screenshots</summary>

| Students                                                                                      | Fee movements                                                                     |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| ![Student list with active status and outstanding balances](docs/screenshots/02-students.png) | ![Movement history including a reversed entry](docs/screenshots/03-movements.png) |

| Debt aging                                                                    | Backups                                                                           |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| ![Debt aging report grouped by overdue buckets](docs/screenshots/04-debt.png) | ![Backup and restore panel with integrity check](docs/screenshots/05-backups.png) |

</details>

## Features

- Student records with active/inactive enrollment and bulk fee adjustment
- Immutable fee, payment, and reversal ledger with derived per-student balances
- Debt tracking by period and aging buckets (current, 1, 2, 3+ months)
- Dashboard KPIs, teacher distribution, and monthly income trends
- Verified online backups, restore, and integrity checks
- Fully offline — no server, no accounts, no telemetry

## Architecture

The application uses a layered architecture inspired by Clean Architecture and Domain-Driven Design principles.

The main goal is to keep business rules independent from the user interface and database implementation.

```
CuotaPro/
├── domain/
│   ├── student.py
│   ├── movement.py
│   └── values.py         # Money, Period
├── application/
│   ├── services/         # command and query services
│   └── dto/              # read models returned to the UI
├── infrastructure/
│   └── database/         # connection, unit of work, repositories
└── ui/
    └── tk/               # factory and handlers.
    └── views/            # ttkbootstrap views, helpers, constants.
    └── main_window.py
```

## Domain Model

The main domain concepts are:

- Student — student information and active/inactive state.
- Movement — immutable financial transaction.

The domain also uses value objects such as:

- Money
- Period

These objects encapsulate validation and domain rules.

## Key Design Decisions

### Business rules in the domain

Financial rules are handled by the domain rather than the UI layer. This keeps the interface focused on presentation and makes the business logic easier to test and maintain.

### Immutable financial movements

Financial movements are not modified or deleted. Reversing a transaction creates a new reversal entry instead, preserving the history of the account.

### SQLite

SQLite was chosen because the application is local, single-user, and intended for small educational institutes. A server-based database would add infrastructure without providing significant benefits for the target use case.

### Separated commands and queries

Write operations and read/reporting operations have different requirements, so query operations use dedicated DTOs and database queries rather than always rebuilding the full domain model.

## Engineering Highlights

- **Immutable ledger.** Movements are never edited or deleted. A correction is a new `REVERSED` entry, and balances are derived from an `effective_movements` SQL view.
- **Defense in depth.** SQLite `CHECK` constraints, unique partial indexes on `(student_id, period)` and reversal targets, and `ON DELETE RESTRICT` foreign keys back up the invariants enforced by `Money`, `Period`, and `Movement`.
- **Backups you can trust.** Online backup via `sqlite3.Connection.backup()` after a `wal_checkpoint(TRUNCATE)`, staged to a temp file and atomically swapped, verified with `PRAGMA quick_check`, and path-contains checked on restore.
- **Durability under load.** WAL journal mode, `SYNCHRONOUS = NORMAL`, a 5000 ms busy timeout, and a `TransactionManager` wrapping every unit of work.
- **Reads that don't bloat memory.** Reporting goes through SQL aggregation and views rather than rehydrating full domain objects.
- **No string-built SQL.** Every statement is parameterized.

## Testing

The project includes automated tests covering core business operations and edge cases, including:

- Student creation and deactivation

- Monthly fee application

- Duplicate fees for the same period

- Payment registration

- Balance calculation

- Transaction reversal

- Invalid operations

```bash
python -m pytest
```

## Known Limitations

- Rehydration from the database validates less than construction does; invalid legacy rows could slip through the domain layer
- Reporting queries are unindexed beyond the primary access paths
- No read models or caching for repeated report loads

These are held back deliberately to keep the system proportionate to a single-user, low-end deployment.

## Getting started

Requires Python 3.11+.

```bash
git clone https://github.com/BenjuMoy/CuotaPro
cd CuotaPro
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

To run in portable mode, create a `portable/` directory next to `main.py` (or the packaged executable). Data, backups, exports, and logs then stay inside it instead of your user profile.

To load the demo dataset, run `python tests/create_dummy_data.py`.

## What I Learned

- Modeling money, periods, and transaction history as a domain layer instead of scattering rules across the UI
- Designing a schema whose constraints hold even when application code is bypassed
- Writing reversible financial operations that preserve audit history
- Building backup, restore, and integrity tooling a non-technical user can run safely
- Choosing the boring solution — SQLite, no framework — because the deployment target was constrained hardware

## License

MIT — see [LICENSE](./LICENSE).

