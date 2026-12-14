# ARUNTECH — Business & Invoice Management System

Full-stack web application for managing the complete invoicing workflow of
Arun Tech Industrial Services Private Limited: Tax Invoices, Export Invoices,
Credit Notes and Debit Notes, with a print engine that produces GST-compliant
A4 sheets, a pending-payment register with receipt attachments, a stored PDF
archive, an aggregate Report Centre (Excel / CSV / PDF export) and a
dashboard.

This document is the master reference for the exported source code:
project structure, technology stack, database schema, API documentation,
environment variables, local development setup and deployment instructions.

---

## 1. Technology Stack

| Layer          | Technology                                             |
|----------------|--------------------------------------------------------|
| Framework      | Next.js 16 (App Router, React 19, Server Components)   |
| Language       | TypeScript 5 (strict mode)                             |
| Styling        | Tailwind CSS 4 + shadcn/ui (new-york style, Radix UI)  |
| Backend        | Next.js Route Handlers (Node.js runtime)               |
| Database       | SQLite via Prisma ORM 6 (`db/custom.db`)               |
| Authentication | Custom: scrypt password hashing + HMAC-signed session cookies |
| PDF capture    | html2canvas-pro + jsPDF + jspdf-autotable (client side)|
| Spreadsheets   | SheetJS `xlsx` (Report Centre Excel export)            |
| Icons          | lucide-react                                           |
| Runtime        | Node.js 20+ (Bun also works; `bun.lock` included)      |

---

## 2. Project Structure

```
├── src/
│   ├── app/                            # Next.js App Router
│   │   ├── layout.tsx                  # Root layout (fonts, providers, toaster)
│   │   ├── page.tsx                    # Entry point (auth gate + app shell)
│   │   ├── globals.css                 # Tailwind 4 theme + invoice-sheet print CSS
│   │   ├── sign-up/page.tsx            # Account self-registration
│   │   ├── forgot-password/page.tsx    # Password recovery request
│   │   ├── reset-password/page.tsx     # Password recovery (single-use token link)
│   │   ├── preview-sheets/page.tsx     # Standalone document sheet preview
│   │   └── api/                        # Backend route handlers (section 6)
│   ├── components/
│   │   ├── app-shell.tsx               # Sidebar navigation + application chrome
│   │   ├── dashboard-view.tsx          # KPIs, billing totals, document counts
│   │   ├── login-view.tsx              # Sign-in form
│   │   ├── auth-brand.tsx              # Auth page branding panel
│   │   ├── saved-documents-view.tsx    # Document register (search / filters / actions)
│   │   ├── reports-view.tsx            # Stored PDF archive UI
│   │   ├── report-centre-view.tsx      # "Choose Documents" aggregate reports + exports
│   │   ├── pending-payment-view.tsx    # Pending payment register + receipt upload
│   │   ├── settings-view.tsx           # Company / GST / bank settings
│   │   ├── app-types.ts                # Shared client-side types
│   │   ├── docs/                       # Document engine (print + edit)
│   │   │   ├── tax-invoice-sheet.tsx   # Tax Invoice A4 sheet
│   │   │   ├── export-invoice-sheet.tsx# Export Invoice A4 sheet
│   │   │   ├── credit-note-sheet.tsx   # Credit Note A4 sheet
│   │   │   ├── debit-note-sheet.tsx    # Debit Note A4 sheet
│   │   │   ├── doc-editor.tsx          # Create / edit forms with live calculations
│   │   │   ├── doc-view-overlay.tsx    # Read-only view overlay
│   │   │   ├── layout-editor.tsx       # Print layout customization (dividers, widths)
│   │   │   ├── layout-geometry.ts      # Layout value model + defaults
│   │   │   ├── offscreen-capture.tsx   # Client-side PDF capture for the archive
│   │   │   └── shared.tsx              # Shared sheet primitives (bands, rows, boxes)
│   │   ├── ui/                         # shadcn/ui primitives (43 components)
│   │   └── hooks/  (src/hooks)         # use-toast, use-mobile
│   └── lib/                            # Business logic and server services
│       ├── auth.ts                     # scrypt hashing, signed sessions, reset tokens, seed
│       ├── db.ts                       # Prisma client singleton
│       ├── doc-server.ts               # Validation + server-side recomputation + CRUD
│       ├── numbering.ts                # Atomic document numbering (counter table)
│       ├── number-to-words.ts          # Amount-in-words engine (INR + foreign currency)
│       ├── states-data.ts              # Indian states + GST state codes
│       ├── pending-payments.ts         # Receipt register service
│       ├── report-centre.ts            # Aggregate report data service (6 report types)
│       ├── report-centre-types.ts      # Report type definitions
│       ├── report-export.ts            # Excel / CSV / PDF download builders
│       ├── doc-constants.ts            # Shared document constants (round2, modes)
│       ├── client-cache.ts             # Client-side caching helpers
│       └── utils.ts                    # cn() and helpers
├── prisma/
│   └── schema.prisma                   # 15 models (section 5)
├── database/
│   └── init.sql                        # Full DDL — 15 CREATE TABLE statements (section 5)
├── public/                             # logo.svg, aruntech-logo.png,
│                                       # login-industrial.jpg, robots.txt
├── scripts/
│   └── seed_counters.ts                # Maintenance: force document counter values
├── package.json / package-lock.json / bun.lock
├── next.config.ts                      # output: "standalone"
├── tsconfig.json                       # @/* path alias → ./src/*
├── tailwind.config.ts / postcss.config.mjs / eslint.config.mjs
├── components.json                     # shadcn/ui configuration
├── Caddyfile                           # Reverse proxy :81 → :3000
├── .env.example                        # Required environment variables (placeholders)
└── README.md                           # This file
```

---

## 3. Running Locally

### Prerequisites
- Node.js 20 or newer (or Bun 1.x)
- npm 10 (bundled with Node) — the `package-lock.json` is committed

### Steps

```bash
# 1. Install dependencies
npm install          # or: bun install

# 2. Create the environment file (see section 4)
cp .env.example .env
#    edit .env — set DATABASE_URL and AUTH_SECRET

# 3. Create the database from the Prisma schema and generate the client
npx prisma db push        # creates db/custom.db with all tables
npx prisma generate       # generates the typed Prisma client

# 4. Start the development server
npm run dev               # http://localhost:3000
```

On first use, the application seeds itself automatically
(`ensureSeed()` in `src/lib/auth.ts`):
- an administrator account (**admin@aruntechindia.com** /
  **Admin@1234** — change this password immediately after the first login
  via *Settings → Change Password*),
- the three document counters (Tax Invoice / Credit Note / Debit Note),
- the singleton company-settings row (GSTIN, PAN, bank details, GST rates).

### Production build

```bash
npm run build     # next build (standalone output) + copies static/public into the bundle
npm start         # NODE_ENV=production bun .next/standalone/server.js
                  # equivalent: node .next/standalone/server.js
```

The production server listens on port **3000**. The included `Caddyfile`
reverse-proxies port 81 to 3000 and is used by the current hosting platform:

```
:81 → reverse_proxy localhost:3000
```

---

## 4. Environment Variables

| Variable       | Required | Example / Default             | Purpose                                                            |
|----------------|----------|-------------------------------|--------------------------------------------------------------------|
| `DATABASE_URL` | Yes      | `file:./db/custom.db`         | SQLite database file path used by Prisma (relative to project root)|
| `AUTH_SECRET`  | Recommended | random 32+ char string     | HMAC key for session tokens. Falls back to a built-in dev secret when unset — always set it in production |
| `PRISMA_LOG`   | No       | `1` enables SQL query logging | Opt-in Prisma query logging to stdout                              |
| `NODE_ENV`     | Auto     | `production`                  | Set automatically by `npm start`; controls cookie `secure` flag    |

`database/` and `.env` are **not** committed. Copy `.env.example` to `.env`
and fill in real values. Never commit the filled `.env`.

---

## 5. Database Configuration

- Engine: **SQLite** (file-based), managed by Prisma 6
- Schema source of truth: `prisma/schema.prisma`
- Live database file: `db/custom.db` — **intentionally NOT included in this
  export** (it contains live records and password hashes). See section 9 for
  how to snapshot or transfer the data.
- `database/init.sql` is the complete DDL (all tables, columns, indexes,
  foreign keys) generated offline from the schema with
  `prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script`.
  Use it to stand up the schema on any SQL-based system without Prisma, or as
  the migration baseline for the centralized Business Management System.

### Tables and relationships

| Model                | Purpose | Relationships |
|----------------------|---------|---------------|
| `User`               | Accounts (ADMIN / EMPLOYEE), scrypt password hashes | 1→N `PasswordResetToken` |
| `PasswordResetToken` | Single-use, 30-minute expiry, SHA-256 token hashes | N→1 `User` (cascade delete) |
| `CompanySettings`    | Singleton row: GSTIN, PAN, SAC, GST rates, bank details, signature block | — |
| `DocumentCounter`    | Atomic numbering sequences per document family | — |
| `TaxInvoice`         | Tax invoices (`ATL/2026-27/NNNN`) | 1→N `TaxInvoiceItem` (cascade) |
| `TaxInvoiceItem`     | Line items (Sl.No., item code, description, UoM, qty, rate, amount) | N→1 `TaxInvoice` |
| `ExportInvoice`      | Export invoices — shares the `TAX_INVOICE` counter family | 1→N `ExportInvoiceItem` (cascade) |
| `ExportInvoiceItem`  | Line items (particulars, UoM, qty, unit price, amount) | N→1 `ExportInvoice` |
| `CreditNote`         | Credit notes (`ATL/CN/26-27/NN`), references an invoice | 1→N `CreditNoteItem` (cascade) |
| `CreditNoteItem`     | Line items | N→1 `CreditNote` |
| `DebitNote`          | Debit notes (`ATL/DN/26-27/NN`) | 1→N `DebitNoteItem` (cascade) |
| `DebitNoteItem`      | Line items | N→1 `DebitNote` |
| `LayoutSetting`      | Per-document-family print layout JSON (dividers, column widths, section heights) | — |
| `PendingPayment`     | Receipt entries against any document (instalments allowed) with receipt image data-URLs | — |
| `StoredReport`       | PDF archive: one row per document (`@@unique(docType, documentId)`), revision-bumped on edit | — |

Indexes: `documentNumber` unique per family, plus indexes on `customerName`,
`documentDate`, `docId` (items), `docType+documentNumber` (payments),
`documentNumber` (stored reports).

### Migration scripts

```bash
# Fresh database from the schema (development workflow used by this project)
npx prisma db push

# Traditional migrations (for fresh deployments; do NOT run against the live DB)
npx prisma migrate dev --name init

# Regenerate the reference DDL (database/init.sql)
npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > database/init.sql

# Generate a data snapshot of the live SQLite database (run on the server)
sqlite3 db/custom.db ".dump" > database/data-snapshot.sql
```

---

## 6. API Documentation

All endpoints live under `/api/*`. Except for registration/login/forgot/reset,
every endpoint requires the `aruntech_session` cookie (HMAC-signed token)
and answers `401 Not authenticated` when absent. Write operations on
documents and payments additionally require `role === "ADMIN"` (`403` otherwise).

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Self-registration. Body: `fullName`, `companyName`, `email`, `mobile`, `password`, `confirmPassword`, optional `role` (`ADMIN` default, `EMPLOYEE`). Validates email, mobile, 8+ char password; rejects duplicate emails (409). |
| POST | `/api/auth/login` | Body: `email`, `password`, optional `remember`. Verifies the scrypt hash (timing-safe), sets the signed session cookie (24 h, or 30 days with `remember`). |
| POST | `/api/auth/logout` | Clears the session cookie. |
| GET  | `/api/auth/me` | Returns the current session payload (`sub`, `email`, `name`, `role`). |
| POST | `/api/auth/change-password` | Body: `currentPassword`, `newPassword`. Verifies current password, rehashes. |
| POST | `/api/auth/forgot-password` | Body: `email`. Issues a single-use reset token (30 min, SHA-256 stored); invalidates older tokens. |
| GET  | `/api/auth/reset-password?token=…` | Validates a reset token. |
| POST | `/api/auth/reset-password` | Body: `token`, `newPassword`. Marks the token used, rehashes the password. |

### Documents (Tax Invoice / Export Invoice / Credit Note / Debit Note)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/documents?type=&search=&dateFrom=&dateTo=&status=` | List documents across the four families (server-side filtering). |
| POST   | `/api/documents` | Create a document. Body: `{ type, …DocBody }` (header fields + `items[]`). The server assigns the next document number atomically, recomputes all totals, and stores. Admin only. Returns 201 `{ type, document }`. |
| GET    | `/api/documents/[id]?type=` | Load one document with its items. |
| PUT    | `/api/documents/[id]?type=` | Update a document (admin only). Server recomputes totals; does not re-issue the number. |
| DELETE | `/api/documents/[id]?type=` | Delete a document and its items (cascade). |

### Numbering, settings, layout, stats

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET  | `/api/next-number?type=` | Peek the next document number **without** consuming it (editor pre-fill). |
| GET  | `/api/settings` | Company settings (GSTIN/PAN/rates/bank/signature block). |
| PUT  | `/api/settings` | Update company settings. |
| GET  | `/api/layout?type=` | Print layout JSON for a document family. |
| PUT  | `/api/layout` | Save layout JSON for a document family. |
| DELETE | `/api/layout?type=` | Reset a family's layout to defaults. |
| GET  | `/api/stats` | Dashboard aggregates (counts per family, completed/pending, INR billing total). Export Invoices are excluded from the rupee total because they bill in foreign currency. A document counts as *completed* when marked COMPLETED **or** fully paid through receipts. |
| GET  | `/api` | Health check. |

### Pending payments (receipt register)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/pending-payments?docType=&search=` | Register rows plus per-document aggregates (pending amount = `amountDue − Σ receivedAmount`, computed server-side). |
| POST   | `/api/pending-payments` | Add a receipt entry. Body: `docType`, `documentNumber`, `customerName`, `documentAmount`, `tdsReceivable`, `amountDue`, `receivedAmount`, `dateOfReceipt`, `modeOfPayment` (`NEFT`/`CASH`/`CHEQUE`), `notes`, optional `receiptName` + `receiptData` (data-URL image). Admin only. |
| PUT    | `/api/pending-payments/[id]` | Update a receipt entry. |
| DELETE | `/api/pending-payments/[id]` | Delete a receipt entry. |
| GET    | `/api/pending-payments/[id]/receipt` | Serve the stored receipt image (data-URL → binary response). |

### Reports

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET  | `/api/reports` | Stored-report archive metadata (never PDF bytes). Single-report staleness lookup via `?docType=&documentId=`. |
| POST | `/api/reports` | Upsert a stored PDF for a document. Body: `docType`, `documentId`, `pdfName`, `pdfData` (base64). Document metadata (number/date/customer/amount) is re-read from the DB, never trusted from the client; `revision++` on edit. |
| GET  | `/api/reports/[id]?download=1` | Fetch a stored PDF (`download=1` → attachment download). |
| DELETE | `/api/reports/[id]` | Delete a stored report. |

### Report Centre ("Choose Documents")

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/report-centre?types=a,b&search=&dateFrom=&dateTo=` | Builds the selected report sections from real saved records. Report keys: `tax_invoices`, `export_invoices`, `credit_notes`, `debit_notes`, `pending_payments`, `payment_received`. The client turns the same sections into Excel (`xlsx`), CSV (UTF-8 BOM) and PDF (`jsPDF + autotable`) downloads — see `src/lib/report-export.ts`. |

---

## 7. Business Logic (preserved verbatim from the running application)

- **Server-side recomputation** (`src/lib/doc-server.ts`): the server always
  recomputes item amounts, Total, Grand Total and Amount-in-Words on every
  create/update. Stored data can never disagree with the calculation rules.
- **Amount modes**: `auto` (Qty × Rate/Unit Price per row) or `manual`
  (typed amounts are kept as entered; totals still recompute).
- **GST auto tax logic**: when enabled (CompanySettings `gstAutoEnabled`),
  choosing a buyer state equal to the supplier state (Tamil Nadu, code 33)
  applies CGST+SGST; any other state applies IGST. Rates come from
  CompanySettings (`gstCgstRate`/`gstSgstRate`/`gstIgstRate`, defaults 9/9/18).
  Empty GST fields mean "not applicable" and the row is hidden on print.
- **Round off**: manual `±roundOff` adjustment added to the Grand Total, or
  `roundOffAuto` which rounds the Grand Total to the nearest whole number.
- **Amount in words**: international wording for export currencies,
  Indian wording (crore/lakh) for INR — `src/lib/number-to-words.ts`.
- **Atomic numbering** (`src/lib/numbering.ts`): numbers are issued inside
  the create transaction via counter-row upsert + unique constraint on
  `documentNumber`. Tax Invoice and Export Invoice deliberately share one
  sequence (`ATL/2026-27/NNNN`); Credit/Debit Notes use their own
  (`ATL/CN/26-27/NN`, `ATL/DN/26-27/NN`). The counter row self-heals if missing.
- **Pending payments**: pending amount = `amountDue − Σ receivedAmount`
  across all instalment rows of a document, recomputed on every read.
- **Stored reports**: the archived PDF is captured client-side from the exact
  final print template, so archive = download = print, byte-for-byte.
- **Print layout customization**: per-family geometry (vertical dividers,
  column widths, section heights) stored in `LayoutSetting` and applied by the
  A4 sheet components; editing handles never appear in print output.

---

## 8. Deployment

### Standalone Node.js deployment (recommended)

```bash
npm ci
npx prisma db push && npx prisma generate
npm run build
NODE_ENV=production PORT=3000 node .next/standalone/server.js
```

`next.config.ts` sets `output: "standalone"`, so the build produces a
self-contained server in `.next/standalone/` (static assets and `public/`
are copied in by the `build` script). Run it behind any reverse proxy with
TLS termination; the included `Caddyfile` shows the platform configuration
(port 81 → 3000).

### Hosting checklist

1. Provision the server with Node.js 20+.
2. Copy the exported project (without `node_modules`), run `npm ci`.
3. Create `.env` from `.env.example`; set `DATABASE_URL` to a persistent
   path and generate a strong `AUTH_SECRET`.
4. `npx prisma db push` to create the schema (first deploy only).
5. Build and start (commands above) under a process manager
   (systemd, PM2, Docker — any of these work; no container file is included).
6. Put the reverse proxy in front (Caddy example in `Caddyfile`) and ensure
   the proxy passes `Host`, `X-Forwarded-For`, `X-Forwarded-Proto` so the
   session cookie gets its `secure` flag in production.
7. Sign in with the seeded administrator and change the default password.

### Moving the data

The live SQLite file is not part of this export. On the running server:

```bash
# cold copy (stop the app first — SQLite must not be written during copy)
cp db/custom.db /backup/aruntech-$(date +%F).db

# or a logical snapshot
sqlite3 db/custom.db ".dump" > /backup/aruntech-$(date +%F).sql
```

Restore by placing the file at the `DATABASE_URL` path before `npm start`.

---

## 9. Export Manifest & Verification

Included in the export ZIP:

- `src/` — complete frontend and backend source (pages, components, API
  route handlers, business-logic libraries, hooks, global CSS)
- `prisma/schema.prisma` — complete database schema
- `database/init.sql` — generated DDL (migration baseline)
- `scripts/seed_counters.ts` — counter maintenance utility
- `public/` — logo, branding images, robots.txt
- All configuration: `package.json`, `package-lock.json`, `bun.lock`,
  `next.config.ts`, `tsconfig.json`, `tailwind.config.ts`,
  `postcss.config.mjs`, `eslint.config.mjs`, `components.json`, `Caddyfile`
- `.env.example` — variable names with placeholder values only
- `README.md` — this document

Deliberately excluded (and why):

| Excluded | Reason |
|----------|--------|
| `.env` | Contains the real `DATABASE_URL` — never exported |
| `db/custom.db` | Live production data with password hashes and receipt images; transfer via section 8 instead |
| `node_modules/`, `.next/` | Regenerated from `package-lock.json` by `npm ci` |
| `.git/` | Local history; export is a clean source snapshot |
| `upload/`, `tmp_crops/`, `tool-results/`, QA/debug scripts | Session working files, not application code |
| `next-env.d.ts` | Auto-generated by `next dev` / `next build` |

Nothing in the running application or its database was modified while
preparing this export: the project was inspected read-only, and only
`README.md`, `.env.example`, `database/init.sql` (generated offline from the
schema) and the ZIP under `download/` were added.
