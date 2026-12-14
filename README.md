# 🛡️ Super Admin Panel — School Management System

The control panel for the platform owner of a multi-school SaaS school management system. It handles onboarding schools, managing their apps and admins, subscriptions and billing, and auditing every sensitive action. It's built with **Flutter** (web, desktop and mobile) and **Supabase**.

This is part of a three-app school management system:

| App | Who uses it | Repo |
|---|---|---|
| School App | School admins and teachers | [`School-app-sms`](https://github.com/geetansh22/School-app-sms) |
| Parents App | Parents and guardians | [`Parents-App-SMS`](https://github.com/geetansh22/Parents-App-SMS) |
| **Super Admin Panel** (this repo) | Platform owner | `Super-Admin-SMS` |

## ✨ Features

- **Dashboard**: platform-wide metrics (schools, students, revenue)
- **School provisioning**: onboard a new school and create its admin account in one flow
- **Schools**: list, search, details and status management
- **School apps**: enable or block app access for each school
- **Subscriptions and billing**: plans, invoices, payments and financial summaries
- **Audit logs**: every super-admin action is recorded, with secrets scrubbed before logging
- **Secure auth**: super-admin login, password recovery and update flow
- **Responsive layout** for desktop, tablet and mobile

## 🛠 Tech Stack

- **Flutter** (Dart 3): web, desktop and mobile
- **Riverpod** for state management, **go_router** for routing
- **Supabase**: Auth, Postgres, RLS and RPC functions
- Layered architecture: `models → repositories → services → features`

## 📁 Project Structure

```
lib/
├── core/          # config, auth state, constants, responsive helpers
├── models/        # school, subscription, invoice, audit log…
├── repositories/  # Supabase data access
├── services/      # business logic
├── features/      # dashboard, schools, provisioning, billing, audit_logs…
├── routing/       # go_router setup
├── theme/         # colors and theme
└── widgets/       # shared UI components
```

## 🚀 Getting Started

```bash
git clone https://github.com/geetansh22/Super-Admin-SMS.git
cd Super-Admin-SMS
flutter pub get

flutter run -d chrome \
  --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co \
  --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

> 🔒 Privileged operations go through Supabase RPCs protected by RLS. The service-role key is never shipped in the client.

## 🧪 Tests

```bash
flutter test
```

## 👤 Author

**Geetansh Dadani** — B.Tech CSE, JECRC Foundation
GitHub: [@geetansh22](https://github.com/geetansh22)
