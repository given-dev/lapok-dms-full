# Lapok DMS — Full Build

Distribution management system for **LAPOK Ventures** (Gulu, Uganda) — warehouse stock, field sales, cash handover, CCBA replenishment, EFRIS fiscal import, fleet GPS, and leadership reporting.

**This folder is the complete system** (all roles and integrations). For the LAPOK leadership demo, use **`lapok-dms-presentation`** instead.

| Folder | Purpose |
|--------|---------|
| **`lapok-dms-full`** (this folder) | All modules + integrations |
| **`lapok-dms-presentation`** | 3-role demo with integration placeholders + business proposal |

Business proposal: `../lapok-dms-presentation/docs/LAPOK_PROJECT_PROPOSAL.md`

Integration blueprints:
- **EFRIS / fiscal cash register:** `docs/EFRIS_FISCAL_INTEGRATION_BLUEPRINT.md`
- **CCBA / MyCCBA:** `docs/CCBA_INTEGRATION_BLUEPRINT.md`
- **RDC role (Accountant):** `docs/RDC_ROLE.md`

---

| Layer | Choice |
|-------|--------|
| **Web UI** | HTML / CSS / JavaScript (session cookie auth) |
| **API** | PHP JSON endpoints under `api/` |
| **Database** | MySQL 8 |
| **Maps** | Leaflet (fleet tracking) |
| **Charts** | Chart.js (live dashboard data) |

## Quick start (XAMPP on Windows)

1. Copy this folder to `C:\xampp\htdocs\lapok-dms-full` (or your web root).
2. Create the database and seed data:

```powershell
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS lapok_dms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
Get-Content database\schema.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\seed.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
```

3. Run migrations (required for CCBA boards, fleet map, PDF exchange, EFRIS, RDC balancing):

```powershell
Get-Content database\migrations\002_ccba_integration.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\003_occd_daily_boards.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\004_fleet_tracking.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\004_efris_integration.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\005_report_exchange.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\006_trim_demo_users.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\007_field_role_emails.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
Get-Content database\migrations\008_rdc_daily_balancing.sql | C:\xampp\mysql\bin\mysql.exe -u root lapok_dms
```

4. Copy environment file and set passwords:

```powershell
copy .env.example .env
php scripts\setup_passwords.php
```

5. Start Apache in XAMPP and open:

**http://localhost/lapok-dms-full/login.html**

### Quick start (PHP built-in server)

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p < database/seed.sql
# Run migrations 002–008 as above
cp .env.example .env
php scripts/setup_passwords.php
php -S localhost:8000 -t .
```

Open **http://localhost:8000/login.html**

## Demo logins

Password for all demo users: **`password123`**

| Email | Role |
|-------|------|
| admin@lapok.ug | Admin |
| executive@lapok.ug | Executive (read-only leadership view) |
| manager@lapok.ug | Manager |
| accountant@lapok.ug | Accountant (RDC) |
| cadet@lapok.ug | Cadet (field) |
| driver@lapok.ug | Driver (field) |

**All demo accounts can log in** (`LEADERSHIP_DEMO_MODE` is off in `assets/app.js`).

## Current scope (stopping point)

| Role | Status | Login |
|------|--------|-------|
| **Manager** | ✅ Polished — stakeholder demo ready | manager@lapok.ug |
| **Accountant (RDC)** | ✅ Daily balancing + depot oversight hub | accountant@lapok.ug |
| **Cadet** | ⏸ Handoff below — not built in this pass | cadet@lapok.ug |
| **Driver** | ⏸ Handoff below — not built in this pass | driver@lapok.ug |

Leadership roles (Accountant/RDC, Executive, Admin) support the reporting chain at a basic level. **Cadet and driver are the remaining roles** — documented below for whoever continues field work.

## Reporting hierarchy

```
Field agents  →  Accountant (RDC)  →  Manager  →  Executive
     (EOD)         daily balancing         (daily brief)   (PDF inbox)
                   + finance pack
```

- Field staff submit end-of-day stock and cash reports.
- **RDC** enters daily balancing (sales × vehicle, recovery, expenses, cash variance) and submits to manager; reconciles cash and sends a **finance pack** PDF.
- Manager confirms sales, handles exceptions, fills CCBA boards, and sends an **executive brief** PDF.
- Executive receives read-only dashboards and PDF reports.

## Roles — handoff notes

### Manager ✅ (complete for this phase)

- **Dashboard** — live metrics, accountant handoff, exception summary, pending sales
- **Approvals** — edit requests, exception center
- **Fleet & customers** — live fleet map with GPS pings, customer list
- **Warehouse** — stock levels, record Coca-Cola deliveries (CCBA order link), dispatch vehicles
- **CCBA** — daily inventory & OCCD boards (incl. SKU map tab), replenishment orders via MyCCBA
- **Reports** — PDF report exchange, sales/financial exports

Sidebar uses **collapsible categories** — click a section (e.g. CCBA, Approvals) to expand its pages.

**Key files:** `assets/manager-ops.js`, `assets/ccba.js`, `assets/occd-boards.js`, `assets/fleet-map.js`, `api/dashboard/manager.php`

---

### Accountant (RDC) ✅ (daily control + depot oversight)

**Demo user:** `accountant@lapok.ug` · display label **Accountant (RDC)** · Resident Depot Commissioner at the depot

The RDC role at LAPOK is broader than bookkeeping — law & order, asset protection, coordination, accounting, and staff welfare. Lapok groups this under one login with an **RDC overview** hub as the landing page.

**Nav (sidebar groups)**
| Section | Pages |
|---------|--------|
| RDC office | RDC overview |
| Accounting | Daily balancing, cash handover, receivables |
| Depot oversight | Site monitoring, stock & assets (view), staff welfare |
| Reports & coordination | Operations dashboard, PDF reports, financial reports |

**Works today (API-backed)**
| Page | What’s live |
|------|-------------|
| **RDC overview** | Hub cards linking to all RDC duty areas + responsibility list |
| **Daily balancing** | `api/rdc/*` — sales × brand × vehicle, recovery, expenses, cash variance; submit to manager |
| **Cash handover** | Pending trip cash confirmations |
| **Site monitoring** | Exception center (low stock, pending cash, edit requests) |
| **Stock & assets** | Warehouse / vehicle stock view |
| **Receivables** | Customer balances |
| **PDF reports** | Finance pack to manager via report exchange |

**Phase 2**
| Page | Gap |
|------|-----|
| **Staff welfare** | Placeholder — use daily balancing notes until HR workflow is defined |

**Key files:** `assets/rdc-balancing.js`, `includes/rdc_balancing.php`, `api/rdc/*`, `database/migrations/008_rdc_daily_balancing.sql`, `docs/RDC_ROLE.md`

---

### Cadet ⏸ (field handoff — not polished)

**Demo user:** `cadet@lapok.ug` · assigned **TUK-001** (tuktuk) · route Owino / Katwe

**Nav (collapsible sidebar)**
| Section | Pages |
|---------|--------|
| My work | My dashboard, My customers, Today's route |
| Sales & EOD | Fiscal receipts, End-of-day report, Return stock |

**Works today (API-backed)**
| Page | What’s live |
|------|-------------|
| **My dashboard** | `/api/dashboard/field_user.php` — vehicle banner, load/sold/remaining, today’s orders |
| **Today's route** | `/api/routes/my_route.php` — stop list with done/pending |
| **My customers** | `/api/customers/fetch_customers.php` via `loadUserCustomers()` |
| **Fiscal receipts** | EFRIS scaffold — `assets/efris.js`, pending receipts API |
| **GPS** | `startFieldLocationPing()` on dashboard → `/api/fleet/location_ping.php` (feeds manager fleet map) |

**Still static / not wired**
| Page | Gap |
|------|-----|
| **End-of-day report** | Static HTML + `alert()` on submit — **not** calling `/api/trips/eod_submit.php` |
| **Return stock** | Static quantities; no API save |
| **My customers** | Static placeholder cards in HTML until page loads API |
| **Add customer** | Modal not wired to API |

**Cadet vs driver:** Cadet is the **sales + receipts** role (tuktuk rider). Expected to ring sales, link fiscal receipts, submit EOD with cash + returns.

**Next when resuming**
1. Wire `page-user-eod` → `POST /api/trips/eod_submit.php` (cash, returns, odometer, notes)
2. Load EOD stock rows from active trip load items (same data as dashboard)
3. Wire return stock page or merge into EOD submit `returns[]` payload
4. Remove static customer cards from `index.html` once API list is reliable
5. Mobile-friendly pass on tuktuk screens (primary cadet device)

**Key files:** `assets/phase45.js` (`loadFieldDashboard`, `loadMyRoute`, `loadUserCustomers`), `assets/efris.js`, `api/trips/eod_submit.php`, `api/dashboard/field_user.php`, `page-user-*` in `index.html`

---

### Driver ⏸ (field handoff — not polished)

**Demo user:** `driver@lapok.ug` · assigned **KCA 201T** (truck) · route Kampala Central

**Nav (minimal — by design)**
| Section | Pages |
|---------|--------|
| Route | Today's route |
| End of day | End-of-day report |

**Works today**
- Same **Today's route** API as cadet (`loadMyRoute`)
- Can be assigned on dispatch with cadet; trip links `driver_id` + `cadet_id`
- EOD API accepts driver or cadet on the trip (`eod_submit.php`)

**Still static / not wired**
- **No driver dashboard** — drivers don’t get `user-dashboard` in nav (only route + EOD)
- **EOD page** — same static placeholder as cadet; submit button does not hit API
- No driver-specific vehicle check (fuel, odometer) wired

**Driver vs cadet:** Driver is **route + vehicle** focus (truck). Cadet on the same trip handles sales/receipts; driver may submit EOD or co-sign — product decision still open.

**Next when resuming**
1. Decide split: driver submits EOD only, or shared form with cadet
2. Wire EOD for driver role (reuse cadet EOD work)
3. Optional driver dashboard: odometer, fuel, trip status only (no sales tables)
4. Test dispatch flow: manager dispatches truck with Ruth (driver) + cadet → both see same trip on route page

**Key files:** `assets/api.js` (driver nav), `api/vehicles/dispatch.php`, `api/trips/eod_submit.php`, `assets/phase45.js`

---

### Other roles (brief)

| Role | Login | Notes |
|------|-------|-------|
| Accountant (RDC) | accountant@lapok.ug | Daily balancing, cash confirm, depot oversight hub, PDF pack to manager |
| Executive | executive@lapok.ug | Read-only + PDF inbox |
| Admin | admin@lapok.ug | Full nav; some modals still placeholder |

## Key modules

| Module | Description |
|--------|-------------|
| **Stock & dispatch** | Warehouse batches, supplier deliveries, vehicle load dispatch |
| **Orders** | Field sales, manager confirmation, edit/cancel requests |
| **CCBA integration** | Low-stock orders, MyCCBA handoff, daily boards, SKU map, stock snapshots — see `docs/CCBA_INTEGRATION_BLUEPRINT.md` |
| **Fleet map** | Vehicle positions from phone GPS or route progress |
| **PDF report exchange** | Generated or uploaded PDFs between Accountant ↔ Manager ↔ Executive |
| **OCCD boards** | Digitized daily inventory and OCCD whiteboards |
| **RDC daily balancing** | Resident Depot Commissioner daily workbook — sales, recovery, expenses, cash variance; replaces Excel — see `docs/RDC_ROLE.md` |
| **EFRIS** | URA fiscal receipt UI (integration scaffold) |

## Configuration

- **`.env`** — database host, name, user, password (overrides defaults in `config/env.php`)
- Deployments in a subfolder (e.g. `/lapok-dms-full`) are supported; `assets/api.js` resolves API paths automatically

## Verify installation

```bash
php scripts/test_connection.php
php scripts/test_phase4.php
php scripts/test_phase5.php
```

## Project structure

```
api/
  auth/           login, logout, me, change_password
  customers/      CRUD, balances, history
  routes/         CRUD, my_route
  users/          fetch, create, edit
  stock/          fetch, receive_delivery, fetch_deliveries
  orders/         create, confirm, edit requests
  vehicles/       fetch, dispatch
  trips/          eod_submit, cash_confirm, dispatch_log
  dashboard/      admin, manager, field_user
  reports/        stock, sales, financial, charts, export_csv, PDF exchange
  ccba/           orders, product_map, stock_sync
  occd/           daily boards
  fleet/          map_tracking, location_ping
  exceptions/     unified exception queue
  rdc/            daily balancing sheets (fetch, save, submit, list)
  efris/          fiscal receipt ingest (scaffold)
  audit/          fetch_log
assets/
  api.js          API client, role navigation
  app.js          auth, stock, orders, nav groups
  phase45.js      dashboards, routes, reports, field
  rdc-balancing.js  RDC daily workbook UI
  manager-ops.js  manager dashboard, dispatch, deliveries, exceptions
  ccba.js         CCBA order workflow
  occd-boards.js  inventory & OCCD boards
  fleet-map.js    Leaflet fleet tracking
  report-exchange.js  PDF inbox/outbox
  efris.js        fiscal receipt linking (cadet/admin)
database/
  schema.sql      base schema
  seed.sql        demo data
  migrations/     incremental upgrades (002–008)
includes/         auth, stock, ccba, occd_boards, fleet_tracking, report_packets, rdc_balancing, efris
docs/             CCBA, EFRIS, and RDC role blueprints
```

## Development notes

- **Manager and Accountant (RDC) are demo-ready.** **Cadet and Driver** are documented above for the next pass — EOD wiring is the main gap.
- Prefer **cartons** in new UI copy (legacy “crates” may still appear in places).
- CSV export works via `LapokAPI.exportCsv()`; leadership PDFs use the report exchange module.
- On Windows, use `Get-Content file.sql | mysql.exe ...` instead of `mysql < file.sql`.
- Six demo accounts only; password `password123` for all (see login page).

## License / context

Internal system for LAPOK Ventures Coca-Cola distribution operations. Preserved in this repo for local development and stakeholder demos.
