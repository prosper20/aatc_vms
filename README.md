# AATC VMS (v1): Visitor Management System

**The first production visitor management system for the Afreximbank African Trade Centre (AATC), Abuja.** Built with Laravel 12, Livewire 3 and MySQL.

Hosts invite guests, security managers approve them, reception checks visitors in and prints passes and access cards, and gate operatives verify visitors with a QR scanner.

> 🔁 This is **v1**. It was later rebuilt as a typed NestJS + Next.js monorepo: **[prosper20/vms](https://github.com/prosper20/vms)** (with screenshots).

---

## Visit lifecycle

```mermaid
flowchart LR
  H[Host / Staff<br/>invites guest or uploads CSV] --> SM[Security Manager<br/>approve · deny]
  SM -- approved --> E[Visitor gets email<br/>with QR code]
  E --> G[Gate operative<br/>scans QR · vehicle check]
  G --> R[Reception VMC<br/>check-in · photo · pass / access card]
  R --> O[Check-out]
  SM -. analytics & exports .-> A[(Visit history<br/>Excel export)]
```

## Features

- **Role-based portals**: Staff (hosts), Security Manager, Reception (VMC), Gate Operative, each with its own dashboard (Livewire components)
- **Invitations**: single or bulk invites via CSV upload (with a sample template), and edit/cancel requests
- **Approval workflow**: approve or deny pending visits, with an approval email (`VisitApprovedEmail`) containing a QR code (`endroid/qr-code`)
- **Gate scanner**: QR verification, visitor search, vehicle logging and host notification
- **Reception**: check-in/out, visitor photos (file upload, base64 or URL), and visitor passes and access cards generated as **printable PDFs** (`dompdf`), including floor/wing details
- **Analytics and history**: visitor history, pending visits, recent activity, and **Excel exports** (`maatwebsite/excel`)
- **Okta SSO** login, i18n language switching, and installable **PWA**

## Tech stack

PHP 8.2 · Laravel 12 · Livewire 3 · Blade · MySQL · Vite · dompdf · endroid/qr-code · Laravel Excel · Okta (OIDC) · Docker

## My role

I was the main developer of v1 (about 59 of 63 commits). I built the staff and VMC Livewire dashboards, CSV import, visitor-history exports, access-card features and the Okta integration.

---

## Run locally

Prerequisites: PHP ≥ 8.2, Composer, MySQL, Node.js and npm.

```bash
git clone https://github.com/prosper20/aatc_vms.git
cd aatc_vms
composer install && npm install
touch .env            # then set APP_*, DB_* (MySQL) and MAIL_* values
php artisan key:generate
php artisan migrate
php artisan serve      # http://127.0.0.1:8000
npm run dev            # assets (npm run build for production)
```

A `docker-compose.yml` / `Dockerfile.local` and `setup.sh` are included for a containerised setup.

## Tests

```bash
php artisan test
```
