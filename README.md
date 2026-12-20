# SkinFlow (facesys)

SkinFlow is a multi-tenant SaaS for aesthetic clinics, built with Laravel 12. It centralizes the clinic's day-to-day operation — patients, treatment sessions, scheduling, clinical documentation and subscription billing — in a single system, replacing spreadsheets and paper records.

The product was designed around the workflow of facial aesthetics professionals (botulinum toxin, fillers and related procedures), where each session needs precise records of what was applied, where, and how much, plus signed clinical documents for legal safety.

## What it does

- **Patient records** — full patient registry with treatment history per patient.
- **Treatment sessions with an interactive facial map** — an SVG-based facial map (Alpine.js) where the professional clicks to mark application points; the system auto-detects the anatomical region (frontalis, procerus, corrugators, orbicularis oculi/oris, masseters, mentalis) and records units applied and notes per point.
- **Clinical photos** — before/after photo storage attached to treatment sessions.
- **Prescriptions** — structured prescriptions with items, issue workflow and PDF generation (DomPDF).
- **Contracts and electronic signatures** — contract templates with a template parser, contracts generated per session, and a signature flow for both patient and professional: the patient signs through a tokenized public link, the signature image, signer document, IP address and timestamp are stored, a signature hash is generated from the document hash, and anyone can verify a document's authenticity through a public verification page by hash.
- **Scheduling** — appointment calendar with availability checking, confirm/cancel/no-show states and notifications (created, confirmed, rescheduled, cancelled).
- **Procedures catalog** — per-clinic catalog of procedures linked to sessions and appointments.
- **Multi-tenancy** — each clinic (empresa) is a tenant; a global Eloquent scope plus tenant-context middleware isolate every tenant's data, and policies authorize access per resource.
- **Subscription billing** — plans with feature flags and usage limits enforced by middleware, checkout with Pix (QR code and copy-and-paste) and credit card through the Asaas payment gateway behind a gateway interface (with a manual gateway fallback), webhook handling with signature verification, invoices and payments.
- **Audit trail** — activity log (Spatie) with an admin viewer, plus role-based access (including forced password change for provisioned accounts).
- **Marketing site** — public landing pages (plans, contact, demo, terms, privacy) served by the same application.

## Tech stack

- **Backend:** PHP 8.2+, Laravel 12, Laravel Breeze (auth), Spatie Activitylog, DomPDF
- **Frontend:** Blade, Tailwind CSS, Alpine.js, Vite
- **Database:** SQLite by default (`.env.example`), migrations for all domain tables; queue, cache and sessions on the database driver
- **Payments:** Asaas API v3 (Pix and credit card), sandbox mode supported
- **Tests:** PHPUnit (auth and profile feature tests from Breeze)

## Architecture

The codebase follows a layered Laravel structure:

- `app/Http/Controllers` — thin controllers per resource (patients, sessions, appointments, prescriptions, contracts, signatures, billing, admin)
- `app/Services` — business logic (scheduling availability, signature registration, contract generation, template parsing, payment/subscription handling, tenant context)
- `app/Contracts/PaymentGatewayInterface.php` with `AsaasGateway` and `ManualGateway` implementations
- `app/Models` — 20 domain models (Patient, TreatmentSession, ApplicationPoint, Agendamento, Prescricao, Contrato, Assinatura, Empresa, Plano, Subscription, Invoice, Payment, …)
- `app/Scopes/EmpresaScope.php` + `app/Traits/BelongsToEmpresa.php` — automatic tenant isolation
- `app/Policies` — per-resource authorization
- `app/Http/Middleware` — subscription status, plan limits, plan modules, feature flags, tenant context, forced password change
- `resources/js/components/facial-map.js` — the interactive facial map component
- `database/` — 28 migrations, factories for every domain model, seeders for plans/billing

A `DEPLOY.md` in the repository documents the production deployment procedure.

## Running locally

Requirements: PHP 8.2+, Composer, Node.js.

```bash
git clone https://github.com/franciscomduarte/facesys.git
cd facesys
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

For billing, set `BILLING_GATEWAY`, `ASAAS_API_KEY`, `ASAAS_WEBHOOK_TOKEN` and `ASAAS_SANDBOX` in `.env` (the default `manual` gateway runs without an external account). Run the test suite with `php artisan test`.

## Status and next steps

The system is functional end to end — clinic onboarding, patient/session records, facial mapping, signed documents, scheduling and paid subscriptions — and is under active development. Planned next steps:

- Expand automated test coverage beyond auth/profile into the clinical and billing domains
- Patient-facing appointment reminders (e-mail/WhatsApp)
- Reporting dashboards for clinic indicators
- Hardening of tenant onboarding and plan-limit enforcement

## Author

Built by Francisco Carlos Molina Duarte Junior. The interface and domain language are Brazilian Portuguese, as the product targets aesthetic clinics in Brazil (Pix payments, CPF-based signer identification).
