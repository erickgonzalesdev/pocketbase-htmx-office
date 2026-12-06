# Architecture Context

## Why PocketBase + HTMX

Conventional ERP/office suites (Frappe/ERPNext, Nextcloud) are multi-process systems:

- Separate database server (MariaDB/PostgreSQL) with large buffer pools
- Redis for caching and queues
- Multiple application workers (Python/PHP)
- Background job processors
- File preview/media services

The database tier is the dominant resource consumer. A single-process, embedded SQLite design eliminates most of that overhead.

### Resource Profile (small team, light-to-moderate use)

| Aspect              | PocketBase + HTMX     | Frappe/ERPNext          | Nextcloud               |
|---------------------|-----------------------|-------------------------|-------------------------|
| Idle RAM            | ~30–50 MB             | 1–2+ GB                  | 1–2+ GB                 |
| Comfortable RAM     | 256–512 MB             | 4–8 GB                  | 2–8 GB                  |
| Processes           | 1 binary              | Many                    | Many                    |
| Database            | Embedded SQLite       | Separate server         | Separate server         |
| Startup             | <1 second             | Minutes                 | Seconds to minutes      |
| Backup              | Copy `pb_data` folder | Multi-service dump      | DB + files + config     |

## Core Design Principles

1. **Single process** — PocketBase binary owns the database, auth, files, and HTTP serving.
2. **HTMX for UI** — Server returns HTML fragments; browser swaps them. No SPA build step required.
3. **Short transactions** — SQLite is single-writer. Keep write transactions brief.
4. **Hooks for business logic** — Validation, calculations, and side effects live in JavaScript hooks (or Go extensions).
5. **Scope discipline** — Start with contacts, documents, basic invoicing, and a simple ledger. Expand only when needed.

## Suggested Collections

- `users` — built-in auth (extend with role field)
- `contacts` — people and companies
- `documents` — notes, contracts, knowledge base (text + optional FTS)
- `invoices` + `invoice_items` — basic billing
- `transactions` or `ledger_entries` — simple accounting movements
- `files` — via PocketBase file fields on relevant collections
- `tasks` — lightweight tasks / calendar

## Frontend Approach

HTMX is the primary UI layer:

- Static shell in `pb_public/`
- Dynamic fragments rendered by hooks in `pb_hooks/`
- Routes under `/app/` prefix
- Auth via PocketBase cookies/tokens + `$apis.requireAuth()`

Alternative lighter options considered: pure PocketBase admin UI extensions (for internal tools only).

## Limitations to Accept

- High concurrent write volume is constrained by SQLite.
- Complex analytical reporting benefits from careful indexing or occasional export.
- No horizontal scaling of the database process.
- Real-time collaborative editing is out of scope (record-level updates only).

## Next Steps for a Working Prototype

1. Define collections in the admin UI.
2. Implement contacts list + create + edit + delete with HTMX.
3. Add basic document notes.
4. Add a simple invoice form with line items.
5. Wire auth so routes require login.
6. Add a minimal ledger entry flow.

This remains intentionally small. Feature growth should be driven by actual use rather than parity with full ERP systems.
