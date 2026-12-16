<div align="center">

# HES Connect (Vue frontend)

**Single-page web client for HES Connect, a healthcare ecosystem platform connecting patients with facilities, doctors and pharmacies in Gaza.**

![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-3-FFD859)
![vue-i18n](https://img.shields.io/badge/i18n-EN%20%2F%20AR-blue)

</div>

## Overview

This repository is the Vue 3 frontend of HES Connect. It combines a public website with role-based dashboards in a single app:

- **Public site** for visitors and patients: facility and doctor discovery, articles, patient stories, job posts, contact form, newsletter subscription, donations, appointments, prescriptions, medication requests, favorites and an AI consultation page.
- **Facility dashboard** (`/dashboard`) for facility staff: appointments, patients, prescriptions, schedules, unavailability, medicines, reviews, jobs, reports, articles and messages, gated by permissions.
- **Platform (admin) dashboard** (`/platform`) for system administrators: organizations, facilities, users, roles and permissions, content, finance, audit logs and analytics.
- **Organization dashboard** (`/organization`): currently a single dashboard route.

The data layer is a separate Laravel REST API (sibling repository `HES-Connet`). This app talks to it through Axios, with Sanctum cookie and bearer-token support, and receives realtime events through Laravel Echo and Pusher.

## Screenshots

Captured from the Vite dev server with **no backend running**, so data-driven pages show empty states.

| Home | About |
|------|-------|
| ![Home](docs/screenshots/home.png) | ![About](docs/screenshots/about.png) |

| Login | Register |
|-------|----------|
| ![Login](docs/screenshots/login.png) | ![Register](docs/screenshots/register.png) |

| Facilities (empty state, API offline) |
|---------------------------------------|
| ![Facilities](docs/screenshots/facilities.png) |

The authenticated dashboards need a running backend and a signed-in account, so they are not pictured.

## Key features

| Area | Status | Notes |
|------|--------|-------|
| Public pages (home, facilities, doctors, about, contact, stories, testimonials, articles, jobs) | Implemented | Routes in `src/router/index.js` |
| Authentication (login, register, forgot/reset password, email verification) | Implemented | Google sign-in button also present (`VITE_GOOGLE_CLIENT_ID`; a demo account is used when unset, per `.env.example`) |
| Workspace selection | Implemented | Staff with several memberships choose a workspace; its id is sent as `X-Workspace-Id` |
| Permission-based access | Implemented | Route meta `permission(s)` and directives `v-permission`, `v-permission-any`, `v-permission-all` |
| Patient area | Implemented | Appointments, prescriptions, medication requests, conversations, stories, favorites, profile |
| Facility dashboard | Implemented | See `/dashboard/*` routes |
| Platform dashboard | Implemented | See `/platform/*` routes |
| Realtime | Implemented | Laravel Echo over Pusher, private channel auth through `/broadcasting/auth` |
| Internationalization | Implemented | English and Arabic (`src/locales`), choice stored in `localStorage` |
| Dark mode | Implemented | Class-based theme stored in `localStorage` |
| Rich text, charts, calendar, maps, 3D | Implemented | TipTap, Chart.js and ApexCharts, FullCalendar, Leaflet, Three.js |
| Donations and subscriptions | Implemented (UI) | Donation result pages and newsletter verify/manage/unsubscribe pages; Stripe handling is on the backend |
| Mock public data | Partial | `src/api/public.js` falls back to `mockPublicData` when `VITE_API_URL` is empty or a request fails |
| Automated tests | Not present | No test runner or test files |

## Tech stack

| Layer | Technology | Version (package.json) |
|-------|------------|------------------------|
| Framework | Vue (Composition API, `<script setup>`) | ^3.5.34 |
| Build tool | Vite with `@vitejs/plugin-vue` | ^8.0.12 / ^6.0.6 |
| Routing | vue-router | ^4.6.4 |
| State | Pinia | ^3.0.4 |
| Styling | Tailwind CSS (`@tailwindcss/vite`, typography) | ^4.3.0 |
| i18n | vue-i18n | ^9.14.5 |
| HTTP | Axios | ^1.17.0 |
| Realtime | laravel-echo, pusher-js | ^2.3.7, ^8.5.0 |
| Charts | chart.js with vue-chartjs, ApexCharts | ^4.5.1, ^5.3.3, ^5.15.0 |
| Calendar | FullCalendar (core, daygrid, timegrid, interaction, moment, vue3) | ^6.1.21 |
| Editor | TipTap (starter-kit, image, link, placeholder, text-align, underline) | ^3.26.0 |
| Other | Leaflet, Three.js, Swiper, AOS, motion, marked, DOMPurify | see `package.json` |

## Architecture

```mermaid
flowchart LR
  Browser["Vue 3 SPA"] --> Router["vue-router with guards"]
  Router --> Views["Views and layouts"]
  Views --> Composables["Composables"]
  Views --> Stores["Pinia stores"]
  Composables --> Services["Service modules"]
  Stores --> Services
  Services --> Axios["axiosClient"]
  Axios -->|"REST /api"| API["Laravel API HES-Connet"]
  Echo["Laravel Echo"] -->|"WebSocket"| Pusher["Pusher"]
  Pusher --> API
  Views --> Echo
```

Request handling in `src/axiosClient.js`: base URL from `VITE_API_BASE_URL`, credentials and XSRF token enabled, `Accept-Language` from the stored language, `Authorization: Bearer` when a `token` is in `localStorage`, and `X-Workspace-Id` from the active workspace. `csrfCookie()` fetches `/sanctum/csrf-cookie`.

The router guard (`router.beforeEach`) initializes the auth store, redirects unauthenticated users to `/login?redirect=...`, forces workspace selection for staff, and checks the route `dashboard` and `permission` meta (`unauthorized` page on failure).

## Project structure

```text
.
├── index.html               # Entry HTML, early dark-mode script, Material Symbols font
├── vite.config.js           # Vue + Tailwind plugins, "@" alias to src
├── .env.example             # Environment variable template
├── public/                  # Static assets (favicon, icons)
├── docs/screenshots/        # README screenshots
└── src/
    ├── main.js              # App bootstrap (Pinia, i18n, router, directives, AOS)
    ├── App.vue
    ├── axiosClient.js       # Configured Axios instance
    ├── router/index.js      # Routes and navigation guards
    ├── layouts/             # FacilityLayout
    ├── views/
    │   ├── front/           # Public site and patient pages
    │   ├── facility/        # Facility dashboard pages
    │   ├── dashboard/       # Platform (admin) pages and layout
    │   ├── organization/    # Organization dashboard
    │   ├── staff/           # Legacy staff views (some archived)
    │   └── errors/          # Error pages
    ├── components/          # UI components grouped by feature
    ├── composables/         # use* composables (data fetching, helpers)
    ├── stores/              # Pinia stores (auth, workspace, dashboards, ...)
    ├── services/            # API service modules, echo.js (realtime)
    ├── api/                 # Public data fetchers with mock fallback
    ├── shared/              # HTTP helpers, guards, shared components
    ├── platform/, dashboard/# Feature-sliced modules (facilities, patients)
    ├── directives/          # v-permission directives
    ├── locales/             # en.js, ar.js
    └── assets/              # Branding SVGs and images
```

## Prerequisites

- Node.js 20.19+ or 22.12+ (required by Vite 8; this is Vite's documented requirement, not enforced in this repo)
- npm
- A running HES Connect Laravel API for real data (optional for browsing the public shell)

## Installation

```bash
git clone https://github.com/Ali-Waked/HES-Connect-vuejs.git
cd HES-Connect-vuejs
npm install
cp .env.example .env
```

## Environment configuration

Variables read by the code (from `.env.example`; use your own values):

| Variable | Used for |
|----------|----------|
| `VITE_API_BASE_URL` | Axios base URL, for example `http://localhost:8000/api` |
| `VITE_API_URL` | Base URL (no `/api`) for `src/api/public.js`; empty means mock data |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client id for sign-in |
| `VITE_PUSHER_APP_KEY` | Pusher key for Echo |
| `VITE_PUSHER_APP_CLUSTER` | Pusher cluster for Echo |
| `VITE_BASE_URL`, `VITE_API_KEY`, `VITE_SECRET_KEY` | Listed in `.env.example`; not referenced in `src` |

Note: every `VITE_` variable is embedded in the browser bundle, so never put real secrets in them.

## Running

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Vite dev server (default port 5173) |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the built output locally |

## Usage

1. Start the backend API and set `VITE_API_BASE_URL` to it.
2. Run `npm run dev` and open the printed URL.
3. Register or sign in. Patients use the public site; staff and admins are sent to a dashboard based on their memberships and system permissions, and staff pick a workspace first.

Main route groups:

| Prefix | Audience | Examples |
|--------|----------|----------|
| `/` | Public | `/facilities`, `/doctors`, `/articles`, `/jobs`, `/about`, `/contact` |
| `/login`, `/register`, `/forgot-password`, `/verify-email` | Auth | |
| `/appointments`, `/prescriptions`, `/medication-requests`, `/favorites`, `/my-profile` | Signed-in patients | |
| `/dashboard/*` | Facility staff | `appointments`, `patients`, `schedule`, `medicines`, `reports` |
| `/platform/*` | System administrators | `organizations`, `facilities`, `users`, `roles`, `audit-logs`, `invoices` |
| `/organization/dashboard` | Organization members | |

`/facility` and `/facility-owner` are legacy prefixes that redirect to `/dashboard`.

## API usage

The app consumes the backend rather than exposing endpoints. Service modules in `src/services/` wrap the Laravel API (appointments, facilities, prescriptions, roles, reviews, notifications, stories, subscriptions, Stripe and others). For endpoint definitions see the backend repository's `routes/api`.

## Testing

No test framework or test scripts are configured.

## Troubleshooting

- **Pages show "No facilities found" or empty lists**: the API is unreachable or `VITE_API_BASE_URL` is empty. Check the variable and that the backend is running.
- **Redirected to `/login` or `/unauthorized`**: the route requires authentication or a permission your account lacks.
- **Realtime does nothing**: set `VITE_PUSHER_APP_KEY` and `VITE_PUSHER_APP_CLUSTER`; the client authorizes channels at `/broadcasting/auth`.
- **Cookie or CORS errors**: the client sends credentials, so the backend must allow your dev origin and Sanctum stateful domains.

## Roadmap

Suggestions, not commitments:

- Add automated tests (for example Vitest) and a lint setup.
- Remove unused variables from `.env.example` and legacy views under `src/views/staff`.
- Capture authenticated dashboard screenshots against a seeded backend.

## Contributing

Fork the repository, create a feature branch, verify `npm run build` succeeds, and open a pull request describing the change.

## License

No license file is present; all rights reserved by the author unless stated otherwise.

## Author

GitHub: [Ali-Waked](https://github.com/Ali-Waked)
