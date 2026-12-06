# PocketBase + HTMX Minimal Office

A super-minimal ERP/office suite prototype built on PocketBase and HTMX.

Single binary, embedded SQLite, extremely low resource usage (~30–50 MB idle). Designed as a practical alternative to heavier stacks like Frappe/ERPNext or Nextcloud for small teams or personal use.

## Goals

- Contacts / simple CRM
- Documents with search
- Basic invoicing and lightweight ledger
- File attachments
- Tasks / calendar notes
- User auth and permissions

All in one process. No separate database server, Redis, or worker fleet.

## Quick Start

1. Download the PocketBase binary for your platform from https://pocketbase.io
2. Place it in this directory
3. Create the initial admin account:
   ```bash
   ./pocketbase superuser upsert admin@example.com 'your-secure-password'
   ```
4. Start the server:
   ```bash
   ./pocketbase serve
   ```
5. Open http://127.0.0.1:8090/
6. Create the collections described in `CONTEXT.md` via the admin UI at http://127.0.0.1:8090/_/ or via migrations.

## Project Structure

```
pb_public/          # Static frontend (HTMX shell)
pb_hooks/           # Server-side routes and business logic
  views/            # HTML templates (Go html/template)
CONTEXT.md          # Design decisions and architecture
README.md
```

## Development Notes

- Custom routes live in `pb_hooks/*.pb.js` and use `routerAdd`.
- HTML is rendered with PocketBase's `$template` helper.
- Prefix application routes with `/app/` to avoid colliding with `/api/`.
- Protect routes with `$apis.requireAuth()`.
- Business rules belong in record hooks or route handlers so they stay consistent.

See `CONTEXT.md` for the full architectural rationale and resource comparison.
