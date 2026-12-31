⚠️ This is proprietary software. All rights reserved. 
See LICENSE for details. Unauthorized code copy and use or distribution is prohibited.
<div align="center">

<img src="./frontend/public/event-logo-with-icon-and-name-with-dark-bg.png" alt="EventCure Logo" width="300" />

# EventCure — Hospitality Operations Platform

**The all-in-one platform for event hospitality teams who demand precision at scale.**

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb)](https://mongodb.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT%20%2B%20Google%20OAuth-000000?style=flat-square&logo=jsonwebtokens)](https://jwt.io/)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=flat-square)]()
[![Status](https://img.shields.io/badge/Status-Beta-orange?style=flat-square)]()
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=flat-square&logo=pwa&logoColor=white)](#-installable-app-pwa)

[Live Site](https://eventcure.in) · [User Manual](https://eventcure.in/manual) · [CSV Import Guide](https://eventcure.in/import-guide) · [Install as App](#-installable-app-pwa) · [Report Bug](https://github.com/Kushdeveloper68/event-hospitality-platform/issues) · [Request Feature](https://github.com/Kushdeveloper68/event-hospitality-platform/issues) · [Contact](mailto:hello.eventcure@gmail.com)

---

![EventCure Dashboard Preview](./frontend/public/landing-page.png)
> *Screenshot: Operations Dashboard showing live event KPIs, activity feed, and events table*

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Who This Is For](#-who-this-is-for)
- [Key Features](#-key-features)
- [Bulk CSV Import](#-bulk-csv-import)
- [Installable App (PWA)](#-installable-app-pwa)
- [Signup Source Tracking](#-signup-source-tracking)
- [Performance](#-performance)
- [Module Breakdown](#-module-breakdown)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [API Overview](#-api-overview)
- [Authentication](#-authentication)
- [Security & Hardening](#-security--hardening)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Screenshots](#-screenshots)
- [Time & Productivity Impact](#-time--productivity-impact)
- [Example Scenarios](#-example-scenarios)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [Support EventCure](#-support-eventcure)
- [Developer](#-developer)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 🎯 About the Project

EventCure is a **full-stack hospitality management SaaS platform** (currently in **public beta**) built to replace the chaos of spreadsheets, WhatsApp groups, and disconnected tools that most event teams rely on.

It gives operations teams a **real-time command centre** — one place where guests are registered, rooms are assigned, transport is tracked, service requests are managed, schedules are maintained, and analytics are generated automatically.

> **The problem it solves:** Event operations teams waste hours every day switching between spreadsheets for guests, chat apps for service tickets, and manual logs for transport — all while trying to coordinate dozens of staff across a live event with zero room for error. EventCure replaces all of that with a single, live, purpose-built platform.

**Built for real operations. Designed for speed. Live at [eventcure.in](https://eventcure.in).**

EventCure is **mobile-friendly and installable** — open it on a phone, tablet or laptop and add it to the home screen / desktop as an app (see [Installable App](#-installable-app-pwa)). Floor staff can run check-in, service requests and room assignments straight from their phones.

---

## 👥 Who This Is For

| Role | How EventCure Helps |
|------|---------------------|
| **Event Directors** | Create events, oversee all metrics, generate reports, control access settings |
| **Operations Managers** | Monitor live KPIs, manage check-in flow, resolve service backlogs |
| **Floor Staff** | Process arrivals, raise service tickets, update transport status from mobile |
| **Logistics Teams** | Schedule and track every vehicle, driver, and guest movement |
| **Hotel & Venue Teams** | Manage room inventory, track occupancy, assign guests to rooms |
| **Hospitality Agencies** | Run multiple client events from a single organization dashboard |

### Industry Fit

- 🏢 **Corporate Summits & Conferences** — Multi-day, multi-session, VIP-heavy events
- 💍 **Luxury Weddings** — High-touch guest handling, dietary needs, seating coordination
- 🏟️ **Sports & Entertainment** — Large-scale check-in, suite management, F&B coordination
- 🏥 **Healthcare Conferences** — Delegate accreditation, parallel track management
- 🏨 **Hotel & Resort Events** — Deep room inventory integration, housekeeping workflows
- 🏛️ **Government & Diplomatic Events** — Protocol-aware VIP management, restricted access

---

## ✨ Key Features

### 🔐 Authentication & Security
- Email + OTP signup flow with 10-minute expiry (OTP delivered through the **Gmail API**)
- JWT-based session management with httpOnly cookies
- **Google OAuth 2.0** (Passport.js) for one-click sign-in
- Password reset via secure OTP email flow (3-step)
- Per-event data isolation — ownership is verified on every event-scoped request; the guest, room and bulk-import handlers **fail closed** (a request with no authenticated user is rejected with `401`, never waved through)
- `helmet` security headers, global rate limiting, and request-size limits (see [Security & Hardening](#-security--hardening))
- Google sign-in also brings the user's **profile photo**, shown as their avatar across the app (initials as fallback; only links on Google's own image hosts are accepted)
- Every new account records **where the user came from** (Instagram, WhatsApp, a call…) — see [Signup Source Tracking](#-signup-source-tracking)

### 📊 Operations Dashboard
- Real-time KPI cards: Total Events, Active Events, Guests Today, Pending Check-ins, Open Services
- **Live Events panel** with per-event check-in progress bars
- Paginated activity feed with 30s auto-refresh
- Searchable + filterable events table (Live / Upcoming / Completed)
- Overall check-in rate and event breakdown summary charts
- 90-second auto-refresh of all metrics in the background

### 📅 Event Management
- Create events with name, venue, dates, description, privacy settings
- After creating an event you land **directly inside its workspace** (no detour through the events list)
- **Guided setup checklist** on the Overview tab: add rooms → add guests → add team, with a progress bar and one-click links. It disappears into the live-operations summary once the event is set up
- Status auto-calculation: **Live / Upcoming / Completed** based on current date
- Full event workspace with 10 dedicated tabs per event
- Export complete event workbook (all data, all modules) in one click
- Event archiving (hide without deleting) and permanent deletion with name-confirmation safety gate

### 👥 Guest Management
- Paginated guest master list with server-side search, VIP filter, and status filter (debounced)
- Add/edit guests with 10+ fields: name, email, phone, age, group, VIP flag, **arrival / departure date-time**, special requests
- Arrival date-time is required — it powers the Check-in desk's "Arriving Today" and LATE logic
- **Bulk CSV import** for large guest lists (see [Bulk CSV Import](#-bulk-csv-import))
- Real-time guest count summaries: Total, Checked-in, Remaining
- Inline edit and delete with confirmation dialogs
- Guest linking to rooms and service requests for full visibility

### 🏨 Room Inventory
- Card-based room grid with occupancy progress bars
- Status indicators: Available / Partial / Full
- Room categories: Standard Single, Double, Executive Suite, Meeting Room, ADA Accessible
- One-click guest assignment modal with list of unassigned guests
- **Capacity is enforced on the server** — assigning a guest to a full room returns `409 Room 101 is full (2/2 guests)`; a re-check after saving rolls back the assignment if two staff grab the last bed at the same moment
- **Manage guests** on any occupied room: see who is in it, **remove** a guest to free the bed, or **move** them to another room that still has space (the move is capacity-checked like any assignment)
- Room edits can't shrink capacity below the number of guests already assigned, and guest create/update can't set `room` directly (assignment only goes through the assign endpoint)
- **Event-wide stat cards** (Total Rooms, Total Capacity, Current Occupancy, Available) computed on the server across *all* rooms — they don't change when you move between pages
- **Server-side search and Available / Occupied filters** that search every room in the event, not just the page on screen
- "Export" downloads *every* room matching the current filter, not just the visible page
- Pagination for large room inventories (20 per page)
- **Bulk CSV import** for rooms
- Edit and delete rooms with confirmation

### ✅ Check-in Operations Desk
- **Kanban-style 3-column board**: Arriving Today → Checked-in → Pending Arrivals
- One-click check-in and check-out processing
- LATE badge on overdue arrivals (arrival time has passed)
- VIP visual tagging on all guest cards
- Live status bar showing running totals (Total / Checked-in / Pending)
- Toast notifications for every check-in and check-out action
- Silent background polling for real-time updates
- **Lean, always-live lists** — the three lists fetch only the fields the desk shows, and the check-in desk is never cached, so several staff members always see current data

### 🚌 Transport Coordination
- Log every vehicle trip: guest, driver, vehicle, pickup, dropoff, scheduled time, notes
- Status pipeline: **Scheduled → In Transit → Arrived → Cancelled**
- Status updated with one click from the row action menu
- Metric cards: Total Trips, Scheduled, In Transit, Completed
- Filter tabs: All Trips / Scheduled / In Transit / Arrived
- Pagination (20 per page) for large transport logs
- Export transport log to CSV

### 🛎️ Service Request Ticketing
- Raise tickets for: Housekeeping, Maintenance, Food & Beverage, Valet, Other
- Priority levels: Low, Medium, High, Emergency (with red alert badge for Emergency)
- Link tickets to rooms and guest profiles
- Permission-to-enter checkbox for room access without guest presence
- Status workflow: Open → In Progress → Resolved / Cancelled
- Status changes from inline row action menu (no form reopening needed)
- Search by guest name, room, or ticket ID
- Type and status dropdown filters with one-click clear
- Export service log to CSV

### 🗓️ Operational Event Schedule (Gantt Timeline)
- 5-workstream timeline: Main Sessions, Transport, Catering, Staffing, Media/AV
- Full 24-hour horizontal timeline with 1-hour markers
- Multi-day navigation via date tabs (auto-generated from event dates + activity dates)
- Colored activity blocks sized to exact duration on the timeline
- Click-to-open activity detail side panel
- Activity statuses: Confirmed, Pending, Active, Cancelled
- Inline "Add Block to [Workstream]" on hover for fast entry
- Edit and delete from the detail panel

### 👷 Team Management
- Register event staff with name, email, role, and status
- 7 predefined roles: Event Director, Event Lead, Logistics, Floor Staff, Technical Support, Guest Relations, Admin
- One-click Active ↔ Inactive status toggle from the row action menu
- Filter by role and status; search by name or email
- Pagination (20 per page) for large teams
- Summary cards: Total, Active Now, Off Duty
- **Bulk CSV import** for team members

### 📈 Analytics & Reports

**Per-Event Analytics (8 tabs):**
- Overview: KPI cards + check-in by hour bars + service type breakdown + transport status + room occupancy donut
- Guests: Check-in trend, arrival distribution by hour, age breakdown, transport mode analysis, VIP rate, top groups
- Rooms: Occupancy rate donut, type breakdown, per-room utilization detail table
- Services: Volume by type, urgency distribution, resolution rate, recently resolved items
- Transport: Trip timeline by hour, status breakdown, top drivers, most popular routes
- Team: Active rate donut, role distribution with progress bars
- Schedule: Workstream breakdown, status pipeline, upcoming activities list
- Activity: Daily trend (7 days), log types breakdown, priority distribution donuts

**Organization Analytics Dashboard (cross-event, 5 tabs):**
- Overview: Monthly check-in trend (line chart), registration trend (bar chart), VIP analytics, service breakdown, room occupancy donut
- Guests: Registration and check-in trend charts
- Services: Organization-wide service volume, status pipeline, urgency distribution
- Operations: Room types, transport fleet, team roles, activity log analysis
- Events: Sortable table of all events with per-event KPIs, CSV export

**CSV Exports (per event):** Guests, Services, Transport, Full Workbook

### 🔔 Activity & Notification Logs
- Real-time audit trail for all operational events across all events
- 7 log types: check-in, check-out, registration, service, transport, room-assignment, schedule
- 3 priority levels with visual indicators: Critical (pulsing red), High (orange), Normal (gray)
- Combined filters: search text, event, type, priority, date range
- Active filter chips with one-click removal
- Pagination (20 per page) with total count display
- 30-second auto-refresh in the background
- Export filtered log to CSV

### 📥 Bulk CSV Import
Add guests, rooms or team members in bulk instead of filling forms one by one. See the dedicated [Bulk CSV Import](#-bulk-csv-import) section.

### 🖼️ Public Website & Event Covers
- Landing page with the product mockup, a click-to-play **walkthrough video**, an **event-type photo mosaic** (weddings, receptions, sangeet, conferences, corporate retreats, festivals) and a lazy-loaded isometric **guest-journey illustration**
- **Event cards show a cover photo** picked from the event's name/description (wedding, reception, sangeet, conference, corporate, festival, or a default). Photos live in [`frontend/public/images/events/`](frontend/public/images/events); a missing photo simply falls back to the card's gradient
- `event.coverImage` is already honoured if present, so letting users upload their own cover later needs no card changes

### 🛠️ Platform Admin Dashboard
- Admin-only page (`/admin`, backed by `GET /api/admin/stats`) with platform-wide totals, a 14-day signup trend, top organizers and recent signups
- **Signup sources** table: signups per channel, how many verified their email, and how many went on to **create an event** (activation) — see [Signup Source Tracking](#-signup-source-tracking)

### 📱 Installable App & Mobile
Install EventCure on Android, iOS or desktop and launch it like a native app — standalone window, home-screen icon, shortcuts, and an in-app prompt when a new version is ready. See [Installable App (PWA)](#-installable-app-pwa).

### ⚙️ Settings
- **Organization settings:** Profile, Organization info, Appearance/theme, Security (password change), Notifications
- **Event settings:** Core info + URL slug + timezone, Access permissions (public registration, approval, self check-in, waitlist, max capacity), Notification preferences per event, Danger zone (archive / delete)
- **Dark mode:** Light / Dark / System themes, synced to account

---

## 📥 Bulk CSV Import

Available on the **Guests**, **Rooms** and **Team** tabs via the **Import CSV** button next to the regular *Add* button.

**Flow:** download the sample template → fill it in (Excel / Google Sheets, saved as `.csv`) → upload → preview the first rows → import. Every row is validated independently, so a few bad rows never block the rest; the result screen lists exactly which row failed and why.

| Module | Required columns | Optional columns |
|--------|------------------|------------------|
| **Guests** | `fullName`, `arrivalDatetime` | `email`, `phoneNumber`, `age`, `groupName`, `vipStatus`, `departureDatetime`, `specialRequests` |
| **Rooms** | `number` | `capacity`, `type` (`standard`, `double`, `suite`, `meeting`, `accessible`), `notes` |
| **Team** | `name`, `email` | `role` |

- **Date format:** `YYYY-MM-DD HH:mm` (24-hour), e.g. `2026-10-06 14:00`; a bare `YYYY-MM-DD` is treated as midnight. `departureDatetime` must be after `arrivalDatetime`.
- **Limits:** up to 1000 rows per import; team emails must be unique per event.
- **Templates:** ready-made files live in [`frontend/public/templates/`](frontend/public/templates) and are linked from the in-app **[CSV Import Guide](https://eventcure.in/import-guide)** page and the site footer.
- **API:** `POST /api/guests/bulk-import`, `POST /api/rooms/bulk-import`, `POST /api/team/bulk-import` — body `{ "event": "<eventId>", "rows": [ ... ] }`, response `{ success, createdCount, failedCount, failed: [{ row, reason }] }`.

---

## 📱 Installable App (PWA)

EventCure is a **Progressive Web App**: the same website, but installable and app-like on every platform — no app-store needed.

### How users install it

| Platform | How |
|----------|-----|
| **Android (Chrome / Edge)** | Open [eventcure.in](https://eventcure.in) → tap the in-app **Install** banner (or browser menu → *Install app*) |
| **Desktop (Chrome / Edge)** | Click the **Install** banner or the install icon in the address bar |
| **iPhone / iPad (Safari)** | Share → **Add to Home Screen** (iOS has no install event, so the app shows a short hint instead) |

### What you get

- Standalone window (no browser UI), home-screen / desktop icon, themed status bar (`#032f1e`)
- Opens straight into `/dashboard`; long-press the icon for **Dashboard** and **Events** shortcuts
- Install banner can be dismissed (it stays hidden for 7 days) and is never shown inside the installed app
- **"New version available" prompt** — updates are *prompt-based* (`registerType: 'prompt'`) so a live check-in session is never reloaded under staff's feet; the app also checks for updates every hour

### What is (and isn't) cached

- **Cached:** the app shell only — JS, CSS, HTML, icons — plus Google Fonts, so repeat visits load fast
- **Never cached:** `/api/*`, Google OAuth and auth callbacks. All data always comes live from the server, so check-in lists, rooms and guest counts are never stale
- Large marketing images (e.g. `landing-page.png`) are deliberately excluded from the precache

### Where it's configured

| File | Purpose |
|------|---------|
| [`frontend/vite.config.js`](frontend/vite.config.js) | `vite-plugin-pwa` config: manifest, Workbox rules, cache exclusions |
| [`frontend/src/components/PWAManager.jsx`](frontend/src/components/PWAManager.jsx) | Install banner (Android/desktop), iOS hint, update prompt — mounted once in `App.jsx` |
| `frontend/public/pwa-192x192.png`, `pwa-512x512.png`, `pwa-maskable-512x512.png`, `apple-touch-icon.png` | App icons (incl. a maskable icon for Android) |

### Testing the PWA locally

The service worker is **disabled in `npm run dev`**. To test install and offline behaviour, build and preview:

```bash
cd frontend
npm run build
npm run preview      # serves the production build with the service worker
```

Then open DevTools → **Application** (manifest, service worker) and run a **Lighthouse** audit. Installability requires HTTPS, which Vercel provides in production (`localhost` also counts as secure).

---

## 📈 Signup Source Tracking

Know which channel brings real users — not just visitors. Tag the links you share:

```
https://eventcure.in/?utm_source=instagram&utm_medium=bio
https://eventcure.in/?utm_source=whatsapp&utm_medium=dm
https://eventcure.in/?utm_source=call&utm_medium=followup&utm_campaign=oct-planners
```

(`?ref=instagram` works as a shorthand.)

**How it works**
- On first load the app remembers the visitor's source in `localStorage` (**first touch, kept for 30 days**). A new explicitly tagged link replaces it; `utm_source=pwa` (the installed app launching) is ignored.
- Untagged visits fall back to the **referring site** (Instagram, Facebook, WhatsApp, Google, LinkedIn…), or `direct`.
- On signup it is saved on the user as `signupSource` (`source`, `medium`, `campaign`, `referrer`, `landingPath`, `capturedAt`) plus `signupMethod` (`email` | `google`). Email signup sends it in the request body; for **Google** it rides through Google's redirect in the OAuth `state` parameter (`/api/users/auth/google?src=…`) and is saved only when a *new* account is created.
- Everything coming from the browser is sanitised server-side to a few short plain-text fields; an existing user signing in again is never re-attributed.

**Where to read it:** Admin Dashboard → *Signup sources* (signups, verified, created an event, activation %) and a *Source* column in *Recent signups*.

**Good to know**
- Accounts created before tracking started show as `unknown`.
- Instagram opens links in its in-app browser; if the visitor continues in Chrome the source is lost (different browser), so a few Instagram signups will read as `direct`.
- Code: [`frontend/src/utils/attribution.js`](frontend/src/utils/attribution.js), [`backend/helpers/attribution.js`](backend/helpers/attribution.js).

---

## ⚡ Performance

Switching event-workspace tabs used to refetch everything each time. Now:

- **GET cache** ([`frontend/src/api/requestCache.js`](frontend/src/api/requestCache.js), rules in `api/axios.js`): successful GETs are kept for **30 s** (Overview 15 s, activity logs 10 s). Identical simultaneous requests share one network call; entries are keyed per auth token; errors are never cached.
  - **Any write (POST/PUT/PATCH/DELETE) clears the whole cache**, so you never see stale data after your own change.
  - **Never cached:** auth/account routes, the **live check-in desk**, exports. Opt out per call with `{ cache: false }`.
  - Trade-off: a change made by *another* user can take up to 30 s to appear (except on the check-in desk).
- **Lean payloads:** check-in lists and the guest list use `.lean()`; check-in fetches only the fields the desk displays; pickers (assign-to-room, transport and service-request forms) ask for `slim=true` and receive just name / contact / room — rooms in slim mode skip the occupancy aggregation entirely.
- **Database indexes** on every `event`-scoped collection (guests: `event+createdAt`, `event+checkedIn+arrivalDatetime`, `room`; rooms, transport, service requests, schedule, activity logs; users: `signupSource.source`) so list queries stop scanning whole collections. They are created automatically on first deploy, which can take a moment on a large collection.
- **Code splitting:** the guest-journey illustration (~375 KB) is a separate chunk that only loads when the section is about to scroll into view.

---

## 🧩 Module Breakdown

```
EventCure
├── Auth
│   ├── Email signup with OTP verification
│   ├── Email/password login
│   ├── Google OAuth 2.0 (Passport.js)
│   └── Password reset (OTP flow, 3 steps)
│
├── Dashboard
│   ├── KPI metric cards (auto-refresh 90s)
│   ├── Live Events panel
│   ├── Recent Activity feed (paginated)
│   └── Events table (filterable + searchable)
│
├── Events Directory
│   ├── Event listing with status badges
│   ├── Search and status tabs
│   └── Create new event form
│
├── Event Workspace (per event, 10 tabs)
│   ├── Overview (setup checklist + quick stats + activity table)
│   ├── Guests (master list + CRUD + CSV import)
│   ├── Rooms (inventory + assignment + CSV import)
│   ├── Check-in (Kanban operations desk)
│   ├── Transport (log + status management)
│   ├── Service (ticket system)
│   ├── Schedule (Gantt timeline)
│   ├── Reports (8-tab analytics + event summary)
│   ├── Team (staff + roles + CSV import)
│   └── Settings (event admin config)
│
├── Organization Analytics Dashboard
│   └── Cross-event metrics, charts, CSV export
│
├── Activity Logs
│   └── Real-time audit trail, filters, CSV export
│
├── Organization Settings
│   ├── Profile
│   ├── Organization info
│   ├── Appearance (theme)
│   ├── Security (password)
│   └── Notifications
│
└── Pages
    ├── Platform Landing Page (walkthrough video, event-type photo mosaic, guest-journey illustration)
    ├── CSV Import Guide + downloadable templates
    ├── Terms & Conditions
    ├── Privacy Policy
    ├── User Manual
    └── 404 Not Found
```

---

## 🛠️ Tech Stack

### Frontend

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 19 | UI library with functional components and hooks |
| **Vite** | 7 | Build tool and dev server |
| **Tailwind CSS** | 4 | Utility-first styling with dark mode (via `@tailwindcss/vite`) |
| **React Router DOM** | 7 | Client-side routing with protected routes |
| **Axios** | 1.x | HTTP client for all API requests |
| **vite-plugin-pwa + workbox-window** | 2.x / 7.x | Manifest, service worker and update prompts (installable PWA) |
| **Material Symbols** | Latest | Google icon system (variable font, FILL/wght axes) |
| **Context API** | — | Global state: AuthContext, ThemeContext, EventContext |
| **Vitest + Testing Library** | — | Frontend unit tests |

### Backend

| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | 18+ | Runtime environment |
| **Express.js** | 5.x | REST API framework |
| **MongoDB** | Atlas | Primary database |
| **Mongoose** | 9.x | ODM for schema definition, queries and aggregations |
| **JSON Web Tokens** | — | Stateless authentication |
| **Passport.js** | 0.7 | Google OAuth 2.0 strategy |
| **bcryptjs** | — | Password hashing |
| **googleapis (Gmail API)** | 144 | OTP / transactional email delivery over OAuth2 |
| **ExcelJS** | 4.x | Event workbook export |
| **helmet / express-rate-limit** | — | Security headers and request throttling |
| **compression / morgan / cors** | — | Response compression, request logging, CORS |
| **Jest + Supertest + mongodb-memory-server** | — | Backend tests |

### Database Design (MongoDB Models)

```
User              → Organization accounts, hashed passwords, OAuth data
Event             → Event metadata and core info
EventSetting      → Per-event access permissions and preferences
OrgSettings       → Organization-level profile, theme, notifications
Guest             → Per-event attendee profiles (arrival / departure, room, check-in state)
Room              → Per-event room inventory
Transport         → Per-event transport log
ServiceRequest    → Per-event service tickets
Schedule          → Per-event timeline activities
TeamMember        → Per-event staff roster
ActivityLog       → Audit trail for all operational events
```

### Infrastructure & Deployment

| Service | Purpose |
|---------|---------|
| **MongoDB Atlas** | Managed cloud database |
| **Render** | Backend API hosting (`api.eventcure.in`) |
| **Vercel** | Frontend hosting (`eventcure.in`) |
| **Google Cloud Console** | OAuth 2.0 credentials + Gmail API |

---

## 📁 Project Structure

```
event-hospitality-platform/
├── frontend/
│   ├── public/
│   │   ├── templates/              # Downloadable CSV import templates
│   │   │   ├── guests-template.csv
│   │   │   ├── rooms-template.csv
│   │   │   └── team-template.csv
│   │   ├── pwa-192x192.png         # PWA icons (+ pwa-512x512.png, pwa-maskable-512x512.png,
│   │   │                           #   apple-touch-icon.png)
│   │   ├── robots.txt              # Search engine crawl rules
│   │   ├── sitemap.xml             # Public pages for Google Search Console
│   │   ├── images/events/          # Event photos: wedding, reception, sangeet, conference,
│   │   │                           #   corporate, festival, default (.webp)
│   │   └── (logos, landing-page.png, manual images)
│   ├── src/
│   │   ├── api/                    # Axios API service files (one per module) + requestCache.js (GET cache)
│   │   ├── components/             # Shared UI: Footer, Navbar, DashboardNavbar,
│   │   │                           #   CsvImportModal, PWAManager, GoogleSignInButton, EventCover,
│   │   │                           #   EventTypeShowcase, UserAvatar, journey/ (landing illustration), error boundaries
│   │   ├── context/                # AuthContext, ThemeContext, EventContext, ProtectedRoute
│   │   ├── utils/                  # attribution.js (signup source), eventCovers.js (cover photo picker)
│   │   ├── layouts/                # DashboardLayout
│   │   ├── pages/
│   │   │   ├── admin/              # AdminDashboard
│   │   │   ├── auth/               # GoogleAuthSuccess
│   │   │   ├── dashboards/         # Landingpage, MainOprationDashboard, EventDirectory,
│   │   │   │                       #   EventWorkspaceShell, EventSummaryDashboards,
│   │   │   │                       #   EventAnalyticsReports, OrganizationAnalyticsDashboards,
│   │   │   │                       #   OprationalEventSchedule
│   │   │   ├── forms/              # Signup, Login, ResetPassword, CreateNewEvent,
│   │   │   │                       #   GuestDataEntry, RoomconfigurationForm,
│   │   │   │                       #   TransportEntryForm, NewServiceRequest, TeamMemberEntryForm
│   │   │   ├── inventory/          # GuestMasterList, RoomInventoryManagement, CheckInOprationDesk,
│   │   │   │                       #   TransportCoordinationLogs, ServiceRequestLogs,
│   │   │   │                       #   TeamMemberManagement, ActivityAndNotificationLogs
│   │   │   ├── settings/           # OragnizationSetting, EventAdminstrativeSetting, ...
│   │   │   └── others/             # UserManual, ImportGuide, Termsandconditions,
│   │   │                           #   PrivacyPolicy, PageNotFound, modals & empty states
│   │   ├── tests/                  # Vitest suites + API mocks
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── vercel.json                 # SPA rewrites
│   ├── vite.config.js              # Vite + Tailwind + PWA (manifest & Workbox)
│   └── package.json
│
└── backend/
    ├── config/
    │   ├── passport.js             # Google OAuth strategy
    │   └── googleMailer.js         # Gmail API (OAuth2) mail client
    ├── connections/
    │   └── mongodbConnection.js    # MongoDB Atlas connection
    ├── controllers/                # Request handlers
    ├── services/                   # Business logic (incl. bulk-import + aggregations)
    ├── models/                     # Mongoose schemas
    ├── routes/                     # Express route definitions
    ├── middlewares/                # authMiddleware, adminMiddleware, globalLimiter, rateLimiter
    ├── helpers/
    │   ├── emailHelper.js          # OTP generation + email sending
    │   ├── attribution.js          # Sanitises signup-source data from the browser
    │   └── profilePicture.js       # Validates Google profile-photo links
    ├── __tests__/                  # Jest suites (auth, events, middleware, password reset, export, room capacity,
    │                               #   query optimisations, signup source & room guests, profile photo)
    ├── tests/helpers/              # Test app, in-memory DB and auth helpers
    ├── getGmailRefreshToken.js     # One-time script to mint the Gmail refresh token
    ├── server.js
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm
- MongoDB Atlas account (or local MongoDB)
- A Google Cloud project with an **OAuth 2.0 client** and the **Gmail API** enabled
- A Gmail address to send OTP emails from (e.g. a dedicated product mailbox)

### 1. Clone the repository

```bash
git clone https://github.com/Kushdeveloper68/event-hospitality-platform.git
cd event-hospitality-platform
```

### 2. Install dependencies

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Set up environment variables

Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`, then fill them in — see [Environment Variables](#-environment-variables).

### 4. Generate the Gmail refresh token (one-time)

OTP emails are sent through the Gmail API, so the sender account must consent once:

```bash
cd backend
node getGmailRefreshToken.js
```

Open the printed URL, **sign in with the Gmail account you want to send from**, approve, and paste the printed refresh token into `GOOGLE_MAILER_REFRESH_TOKEN`. If your Google app is still in *Testing* mode, add that account under **Audience → Test users**. The script's redirect URI (`http://localhost:5000/oauth2callback`) must be listed in the OAuth client's authorized redirect URIs.

### 5. Run the development servers

```bash
# Terminal 1 — Backend (nodemon)
cd backend
npm start
# Starts on http://localhost:7000

# Terminal 2 — Frontend
cd frontend
npm run dev
# Starts on http://localhost:5173
```

### 6. Open in browser

Navigate to `http://localhost:5173`, sign up, create an event, and follow the setup checklist. To try the importer with real-looking data, use the templates in `frontend/public/templates/`.

> The service worker is off in dev. To test the installable app, run `npm run build && npm run preview` in `frontend/` — see [Installable App (PWA)](#-installable-app-pwa).

---

## 🔐 Environment Variables

### Backend — `backend/.env`

```env
# Server
PORT=7000
NODE_ENV=development

# MongoDB
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/eventcure

# JWT (tokens are issued with a 7-day expiry)
JWT_SECRET=your_super_secret_jwt_key_here

# URLs — used for CORS and for building the Google OAuth callback
CLIENT_URL=http://localhost:5173
SERVER_URL=http://localhost:7000

# Google OAuth client — used for BOTH "Sign in with Google" AND the Gmail API mailer
GOOGLE_CLIENT_ID=your_google_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Gmail API mailer (OTP emails)
# Generate the refresh token once with:  node getGmailRefreshToken.js
GOOGLE_MAILER_REDIRECT_URI=http://localhost:7000/oauth2callback
GOOGLE_MAILER_REFRESH_TOKEN=paste_generated_refresh_token_here
GOOGLE_SENDER_EMAIL=the_gmail_address_you_send_from@gmail.com
```

> `GOOGLE_SENDER_EMAIL` is only the label — the account that actually sends mail is the one that approved the consent screen when the refresh token was generated. If you change the sender account, **regenerate the refresh token** with that account.

### Frontend — `frontend/.env`

```env
# Must include the /api prefix
VITE_API_URL=http://localhost:7000/api
```

### Production values

| Variable | Production value |
|----------|------------------|
| `CLIENT_URL` | `https://eventcure.in` (single canonical origin — CORS allows exactly one) |
| `SERVER_URL` | `https://api.eventcure.in` |
| `VITE_API_URL` | `https://api.eventcure.in/api` |

Add `https://api.eventcure.in/api/users/auth/google/callback` to the OAuth client's **Authorized redirect URIs** and `https://eventcure.in` to **Authorized JavaScript origins**. Redirect `www.eventcure.in` → `eventcure.in` at the hosting level so the browser origin always matches `CLIENT_URL`.

---

## 🌐 API Overview

All API routes are prefixed with `/api`. Signup, login, Google OAuth and password-reset routes are public; everything else requires a valid JWT (`Authorization: Bearer <token>` or the httpOnly cookie). `GET /health` is a public health check.

### Auth (`/api/users`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/signup` | Start signup, send OTP to email |
| POST | `/verify-otp` | Verify OTP, create account, return JWT |
| POST | `/resend-otp` | Resend OTP |
| POST | `/login` | Email + password login |
| POST | `/logout` | Clear session |
| GET | `/auth/google` | Start Google OAuth flow (optional `?src=` carries the visitor's signup source) |
| GET | `/auth/google/callback` | Google OAuth callback |

### Password reset (`/api/password-reset`)

`POST /request` → `POST /verify-otp` → `POST /reset`

### Events (`/api/events`, `/api/event-settings`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/events/create` | Create event |
| GET | `/api/events` | List the organization's events |
| GET / PUT / DELETE | `/api/events/:eventId` | Read, update, delete |
| GET | `/api/event-settings/:eventId` | Event settings |
| PUT | `/api/event-settings/:eventId/core` · `/preferences` · `/archive` | Update core info, preferences, archive state |
| POST | `/api/event-settings/:eventId/generate-slug` | Generate URL slug |
| DELETE | `/api/event-settings/:eventId/delete` | Permanent delete |

### Guests · Rooms · Team

| Resource | Base path | Notes |
|----------|-----------|-------|
| Guests | `/api/guests` | `POST /`, `GET /` (filters: `search`, `vip`, `status`, `page`, `limit`, `slim`), `GET/PUT/DELETE /:guestId`, `POST /bulk-import` |
| Rooms | `/api/rooms` | `POST /`, `GET /` (filters: `search`, `status`, `page`, `limit`, `slim`; returns event-wide `stats` unless `slim`), `GET /export`, `GET/PUT/DELETE /:roomId`, `POST /:roomId/assign` (`409` if the room is full — also how you *move* a guest), `GET /:roomId/guests`, `DELETE /:roomId/guests/:guestId` (remove a guest from the room), `POST /bulk-import` |
| Team | `/api/team` | `POST /`, `GET /`, `GET /summary`, `GET/PUT/DELETE /:memberId`, `POST /bulk-import` |

> Room assignment is only possible through `POST /api/rooms/:roomId/assign`. `PUT/POST /api/guests` ignore any `room` (and, on update, `event`) in the request body; `PUT /api/rooms/:roomId` only accepts `number`, `capacity`, `type`, `notes`.

### Operations modules

| Resource | Base path | Highlights |
|----------|-----------|------------|
| Check-in | `/api/checkin` | `GET /arriving-today`, `/checked-in`, `/pending`, `/summary`; `PUT /:guestId/check-in`, `/:guestId/check-out` |
| Transport | `/api/transport` | `POST /create`, `GET /`, `GET /summary`, `PUT /:transportId/status`, CRUD by `:transportId` |
| Services | `/api/services` | `POST /create`, `GET /`, `GET /summary`, `PUT /:requestId/status`, CRUD by `:requestId` |
| Schedule | `/api/schedules` | `POST /`, `GET /event/:eventId`, `PUT/DELETE /:id` |
| Activity logs | `/api/activity-logs` | `GET /`, `/summary`, `/types` |
| Overview | `/api/overview/:eventId` | Metrics for the event Overview tab |

### Admin (`/api/admin`, admin only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/stats` | Platform totals, 14-day signup trend, top organizers, signup sources (with activation) and recent signups |

### Dashboards, analytics & exports

```
GET /api/main-dashboard                       Main ops dashboard (also /metrics, /recent-activity, /upcoming-events, /active-events)
GET /api/org-analytics/full                   Organization analytics (also /kpis, /checkin-trend, /registration-trend, /vip, ...)
GET /api/event-analytics/:eventId/full        Full event report (also /guests, /rooms, /services, /transport, /team, /schedule, /activity)
GET /api/event-analytics/:eventId/export/guests | services | transport | workbook
GET /api/event-summary/:eventId               Event summary (also /kpis)
GET /api/org-settings                         Organization settings (PUT /profile, /organization, /password, /notifications, /theme)
```

---

## 🔒 Authentication

EventCure uses a dual authentication system:

### Email + Password (OTP Signup)
1. User submits email, password, name, organization name
2. Server sends a 6-digit OTP to the email (valid 10 minutes)
3. User verifies OTP → account created → JWT issued
4. JWT stored in httpOnly cookie + `localStorage` for AuthContext

### Google OAuth 2.0
1. User clicks "Sign in with Google" → redirected to Google consent screen
2. Google redirects to `/api/users/auth/google/callback` (on `api.eventcure.in` in production)
3. Passport.js creates or finds the user in MongoDB
4. Server redirects to `/auth/google/success?token=<jwt>&user=<json>`
5. Frontend `GoogleAuthSuccess` page extracts params, stores JWT, updates AuthContext, redirects to dashboard

### Password Reset
1. User enters email → OTP sent (6-digit, 10-minute TTL)
2. User enters OTP → server issues a short-lived `resetToken`
3. User enters new password → server validates `resetToken`, updates hash

### Protected Routes
All dashboard routes are wrapped in `<ProtectedRoute>` which checks `isAuthenticated` from `AuthContext`. Unauthenticated users are redirected to `/login`.

---

## 📸 Screenshots

> Add your screenshots to `/docs/images/` and update paths below.

| Screen | Preview |
|--------|---------|
| **Landing Page** | ![Landing](docs/images/landing.png) |
| **Operations Dashboard** | ![Dashboard](docs/images/dashboard.png) |
| **Event Workspace** | ![Workspace](docs/images/workspace.png) |
| **Guest Master List** | ![Guests](docs/images/guests.png) |
| **Check-in Desk** | ![Checkin](docs/images/checkin.png) |
| **Transport Logs** | ![Transport](docs/images/transport.png) |
| **Event Schedule** | ![Schedule](docs/images/schedule.png) |
| **Event Analytics** | ![Analytics](docs/images/analytics.png) |
| **Organization Settings** | ![Settings](docs/images/settings.png) |
| **Activity Logs** | ![Logs](docs/images/logs.png) |

---

## ⏱️ Time & Productivity Impact

Where EventCure is designed to save a typical event operations team time. These are **estimates based on common manual workflows**, not measured results — EventCure is in beta and real-world numbers will be published as events run on it.

| Old Process | With EventCure | Estimated Saving |
|-------------|---------------|------------------|
| Guest list in Google Sheets, manually updated | Real-time guest database with search & filters | **2–4 hrs/event** |
| Typing guests, rooms and staff in one by one | CSV bulk import with per-row error reporting | **Hours on large lists** |
| Check-in via paper list or Excel | One-click digital check-in with live counters | **Shorter arrival queues** |
| WhatsApp groups for service requests | Structured ticketing with priority and status | **1–2 hrs/day** |
| Separate fleet spreadsheet for transport | Unified transport log with live status | **~1 hr/day** |
| Manual schedule in PowerPoint | Live Gantt timeline editable by the whole team | **3–5 hrs/event** |
| Post-event report compiled manually | Auto-generated analytics with CSV export | **4–8 hrs/event** |

---

## 💡 Example Scenarios

> Illustrative scenarios showing how teams can use EventCure.

### Conference & Summit Operations
Register 1,200 delegates, assign 200 rooms, coordinate 80 transport legs, manage 6 concurrent workstreams on the schedule — all tracked in one platform from a single operations screen.

### Luxury Wedding Operations
Track 300 guests, log dietary requirements as special requests, assign rooms with VIP tagging for family, coordinate 12 transport pickups, and generate a full report for the venue.

### Corporate Hospitality Event
Manage a 3-day corporate retreat: check-in guests as they arrive, raise housekeeping tickets from the floor, track shuttle buses to golf courses, and give the client a PDF analytics report at the end.

### Healthcare Conference
Handle delegate accreditation (VIP flag), track which sessions guests attend via check-in events, coordinate lunch catering (F&B service requests), and manage speaker transport.

### Government Protocol Events
Restricted guest lists (private events), VIP tagging with special request notes for protocol staff, transport coordination for diplomatic arrivals, and full audit trail in activity logs.

---

## 🛡️ Security & Hardening

- **Ownership checks** — every event-scoped controller verifies the signed-in user owns the event. The guest, room, team and bulk-import handlers fail closed (a missing user is rejected with `401`, never skipped); remaining older handlers are being moved to the same pattern
- **Capacity & mass-assignment guards** — room capacity is enforced server-side, and fields that must not be client-controlled (`room`, `event`) are stripped from guest/room updates
- **Security headers** via `helmet`
- **Rate limiting** — global limiter (1000 requests / 15 min per IP) plus stricter limiters on sensitive routes
- **Request size cap** — JSON / URL-encoded bodies limited to 2 MB (enough for a full 1000-row import)
- **Bulk import guardrails** — authenticated, ownership-verified, capped at 1000 rows, per-row validation; free-text search input is regex-escaped
- **Untrusted browser data is sanitised** — signup-source tags are reduced to short plain-text fields, and a Google profile-photo link is stored only if it is an `https` URL on Google's image hosts
- **PWA safety** — the service worker never caches `/api/*` or auth routes, so sensitive data is always fetched live
- **Single CORS origin** — only `CLIENT_URL` is allowed, with credentials
- **Passwords** hashed with bcrypt; OTPs expire after 10 minutes
- **Secrets** live only in environment variables (see `.env.example`); never commit real values

---

## 🧪 Testing

```bash
# Backend (Jest + Supertest + in-memory MongoDB)
cd backend
npm test
npm run test:coverage

# Frontend (Vitest + Testing Library)
cd frontend
npm test
npm run test:coverage
```

**What is covered**

| Area | Suites |
|------|--------|
| Backend | auth, events, middleware, password reset, event workbook export, room capacity, query optimisations (lean / slim / indexes-friendly queries), signup source + Google OAuth `state` round trip + room guest management, Google profile photo |
| Frontend | auth context, password-reset API, request cache (TTL, invalidation, per-user isolation), signup-source attribution, Manage-guests modal (remove / move / errors), user avatar |

> Several backend suites use `mongodb-memory-server`, which downloads a MongoDB binary on first run (needs internet access). The newer suites mock the models and run without a database.

---

## ☁️ Deployment

| Piece | Where | Notes |
|-------|-------|-------|
| Frontend | Vercel → `eventcure.in` | SPA rewrites in `vercel.json`; set `VITE_API_URL=https://api.eventcure.in/api` |
| Backend | Render → `api.eventcure.in` | Add a `CNAME` for `api` pointing at the Render service; set all backend env vars |
| Database | MongoDB Atlas | Allow the Render service's IPs |
| Auth / Mail | Google Cloud Console | Production redirect URI + origins added to the OAuth client; refresh token minted for the sender account |
| PWA | Vercel (HTTPS) | Manifest + service worker are generated by `vite build`; after a deploy, installed apps show a *new version available* prompt |
| SEO | Google Search Console | Verify via DNS TXT record, then submit `https://eventcure.in/sitemap.xml` |

---

## 🗺️ Roadmap

### In Progress
- [ ] QR code generation for guest self check-in
- [ ] Push notifications (browser + mobile)
- [ ] Bulk WhatsApp / email notifications to guests (room details, arrival info)

### Planned
- [ ] Per-page SEO metadata (React Helmet or pre-rendering) for public pages
- [ ] Multi-language support (i18n)
- [ ] Dedicated iOS & Android app
- [ ] Calendar integration (Google Calendar, Outlook)
- [ ] Payment integration for event ticketing
- [ ] Custom branding / white-label support
- [ ] API webhooks for third-party integrations
- [ ] Role-based access control (RBAC) within an organization
- [ ] Real-time GPS tracking integration for transport

### Completed ✅
- [x] **Remove / move guests between rooms** with the same capacity checks as assignment
- [x] **Signup source tracking** (UTM tags + referrer) with an admin *Signup sources* table showing activation
- [x] Google profile photo as the user's avatar
- [x] **Performance pass** — request cache, lean/slim payloads, database indexes, lazy-loaded landing illustration
- [x] Landing page: event-type photo mosaic, guest-journey illustration, event cover photos on cards
- [x] Platform admin dashboard (`/admin`)
- [x] Full CRUD for all operational modules
- [x] Google OAuth 2.0 integration
- [x] Gmail API mailer (OAuth2) for OTP delivery
- [x] **Bulk CSV import for guests, rooms and team**, with in-app Import Guide and downloadable templates
- [x] Guided event setup checklist and direct redirect into the new event's workspace
- [x] Rooms tab: server-side search/filter and event-wide stats; full-dataset export
- [x] **Installable PWA** — install banner (Android/desktop), iOS add-to-home-screen hint, update prompt, app shortcuts; API calls never cached
- [x] Mobile-first UI/UX refresh — the whole workspace is usable from a phone
- [x] Server-side room capacity enforcement (409 on full rooms, race-safe) and guest/room mass-assignment guards
- [x] Dark mode with system preference detection
- [x] Event analytics with 8-tab drill-down
- [x] Organization-level cross-event analytics
- [x] CSV + Excel workbook export
- [x] Real-time activity audit trail
- [x] 3-step password reset OTP flow
- [x] Event administrative settings with archive/delete
- [x] Gantt-style multi-workstream schedule timeline
- [x] Responsive mobile layout
- [x] Error boundaries with graceful fallback UI
- [x] Terms & Conditions, Privacy Policy, User Manual, CSV Import Guide pages
- [x] SEO basics: `robots.txt`, `sitemap.xml`, Open Graph / Twitter tags, structured data
- [x] Custom domain: `eventcure.in` (app) and `api.eventcure.in` (API)

---

## 🤝 Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'feat: add your feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request with a clear description of the change

### Code Style
- Use functional React components with hooks
- Follow the existing file and folder naming conventions
- Keep API logic in `/api/` files, not inside components
- Dark mode must work for all new UI — use Tailwind's `dark:` variants consistently
- Toast notifications should use the existing toast pattern in each module

---

## ☕ Support EventCure

<div align="center">

  <h3>Like what we're building?</h3>

  <p>
    EventCure is built to make event hospitality operations
    simpler, smarter and more efficient.
  </p>

  <p>
    If you find this project useful or appreciate the work
    behind it, consider supporting its continued development.
  </p>

  <br/>

  <a href="https://buymeacoffee.com/kushdeveloper" target="_blank">
    <img
      src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png"
      alt="Buy Me A Coffee"
      height="55"
      width="217"
    />
  </a>

  <br/><br/>

  <sub>
    Your support helps keep the ideas brewing and the development moving. ❤️
  </sub>

</div>

---

## 👨‍💻 Developer

**Kush Pandit** — Full-stack Developer & UI/UX Designer

- 🌐 Portfolio: [kushdeveloper.me](https://kushdeveloper.me)
- 🎓 Diploma in Computer Engineering, Government Polytechnic Bhuj

- ✉️ Support: [hello.eventcure@gmail.com](mailto:hello.eventcure@gmail.com)

> Built with ❤️ from Gandhidham, Gujarat, India.

---

## 🙏 Acknowledgements

- The isometric **guest-journey illustration** on the landing page is adapted from [**anatomy**](https://github.com/wheresryan22/anatomy) by Ryan, used under the MIT License — the original licence text is kept in [`frontend/src/components/journey/LICENSE-anatomy.txt`](frontend/src/components/journey/LICENSE-anatomy.txt).
- Icons: [Material Symbols](https://fonts.google.com/icons). Fonts: Manrope, DM Sans, Syne, Inter and IBM Plex Mono (Google Fonts).

---

## 📄 License

This project is proprietary software. All rights reserved.

© 2025–2026 EventCure — Kush Pandit. Unauthorized copying, distribution, or use of this codebase is prohibited without explicit written permission from the author.

---

<div align="center">

**EventCure** · Built for teams that can't afford a single missed detail.

[⬆ Back to Top](#eventcure--hospitality-operations-platform)

</div>
