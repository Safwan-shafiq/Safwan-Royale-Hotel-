# Safwan Royale Hotel & Resort — Reservation & Management System

A single-page hotel reservation and front-desk management web app built with vanilla HTML, CSS, and JavaScript — no build step.

## Overview

Safwan Royale is a browser-based system for running the day-to-day front desk of a 50-room, five-floor hotel (10 rooms per floor). It covers the full reservation lifecycle — reserve, modify, cancel, check in, and check out — along with a dashboard, a floor-by-floor room availability grid, guest records, room management, reports with charts, guest feedback, and a contact form.

The interface uses a dark green and gold "luxury" theme and hash-based routing, so each module (dashboard, reserve, reservations, availability, rooms, guests, reports, feedback, contact) is a view within one page.

> **Status:** Portfolio / demo project. Room data is generated in code, the initial feedback entries are sample data, and payment is recorded manually (method + status) — there is no payment gateway. See [Status & limitations](#status--limitations).

## Verified features

- **Dashboard** — KPIs for revenue, occupancy rate, room counts by status (available / reserved / occupied / cleaning / maintenance), check-ins/check-outs, and a recent-activity feed.
- **Reserve a room** — Guest name, email, phone, check-in/check-out dates, room type, and an available-room picker; the total is calculated automatically from the nightly rate × nights. Payment method and payment status (Pending / Paid / Partially Paid) are recorded on the booking.
- **Reservations list** — Search, filter by status and room type, sort, pagination, reservation detail view, and print a reservation.
- **Modify reservation** — Update guest details, dates, room, and payment status for an active booking; the total is recalculated.
- **Cancel reservation** — Cancel a reserved booking and free the room.
- **Check-in / check-out** — Move reserved guests to checked-in; on check-out the room is marked for cleaning.
- **Room availability** — Visual floor-by-floor grid of all 50 rooms with search and status/type filters, plus a room-detail view with status actions (mark cleaning, maintenance, or available).
- **Guests** — Guest index built from reservations, with search and stay history.
- **Room management** — Search/filter all 50 rooms, change a room's type, and set cleaning/maintenance/available status.
- **Reports** — Chart.js charts for occupancy by floor, revenue by room type, booking trend (last 14 days), and reservation status breakdown, with a print-report button.
- **Feedback** — Star-rating review form and review list with average rating; submissions are also posted to a Google Sheet via an Apps Script web app.
- **Contact form** — Sends a message via EmailJS and also logs it to a Google Sheet via Apps Script.
- **Newsletter signup** — Footer email subscribe form (stored locally in the app state).

### Room configuration (as coded)

| Room type | Price / night |
|-----------|---------------|
| Simple | Rs 5,000 |
| Double | Rs 8,000 |
| Delux | Rs 12,000 |

Rooms are generated in code: 50 rooms across 5 floors, with types assigned in a repeating cycle. Reservation workflow: **Reserve → Check-In → Check-Out → room marked Cleaning → Available** (Modify while Reserved/Checked-In; Cancel while Reserved).

## Tech stack

- **Frontend** — HTML5, CSS3, vanilla JavaScript (ES modules), no framework and no build tools
- **Routing** — Hash-based single-page routing (`#/dashboard`, `#/reserve`, …)
- **Database / sync** — Firebase Firestore (one shared document) with real-time `onSnapshot` updates, plus `localStorage` caching and offline fallback
- **Charts** — Chart.js 4 (CDN)
- **Icons** — Font Awesome 6 (CDN)
- **Fonts** — Fraunces, Inter, JetBrains Mono (Google Fonts)
- **Email** — EmailJS browser SDK (contact form)
- **Logging** — Google Sheets via Google Apps Script web app (feedback and contact submissions)

## Project structure

```
Safwan-Royale-Hotel-/
├── index.html   # App shell: header/nav, footer, CDN links, loads app.js as a module
├── styles.css   # Full stylesheet — dark green & gold theme, responsive layout
├── app.js       # All logic: seed data, Firestore/localStorage data layer,
│                # router, every page view, forms, charts, integrations
└── README.md    # This file
```

There are no local image/asset files, no `package.json`, and no environment-variable setup — third-party service configuration is currently written directly in `app.js` (see limitations).

## How to run

No installation or build step. Because `app.js` is loaded as an ES module and imports Firebase from a CDN, serve the folder over HTTP rather than opening the file directly:

```bash
git clone https://github.com/Safwan-shafiq/Safwan-Royale-Hotel-.git
cd Safwan-Royale-Hotel-
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is required for the CDN libraries (Chart.js, Font Awesome, Google Fonts, EmailJS) and for Firebase/Google Sheets sync. If Firestore is unreachable, the app falls back to `localStorage`, and on first run it seeds the 50 generated rooms.

## Usage

1. Open the app and use the top navigation (or the home-page module cards) to move between views.
2. **Reserve** — pick dates and a room type, choose an available room, enter guest details, and confirm; the booking total is calculated for you.
3. **Reservations** — search/filter bookings, open details, print, modify, or cancel.
4. **Check-In / Check-Out** — advance a booking through its stay; check-out sends the room to cleaning.
5. **Availability / Rooms** — see the floor grid and manage room type and status.
6. **Dashboard / Reports** — watch occupancy, revenue, and trends update as bookings change.
7. **Feedback / Contact** — submit a star-rated review or send the front desk a message.

## Live demo

## Status & limitations

This is a working front-end demo/portfolio system, not a production hotel platform:

- **Demo/seed data** — The 50 rooms are generated in code (types assigned by a fixed cycle), there are no seeded reservations, and the two initial feedback reviews are hardcoded sample entries.
- **No authentication or admin login** — Anyone who can open the app can view and change reservations, rooms, and guest details. There is no role separation between guests and front-desk staff.
- **No payment processing** — Payment method/status are manual record-keeping fields only; no card or online payment is taken.
- **Shared single-document database** — All rooms, reservations, and feedback sync to one Firestore document, with `localStorage` as cache/fallback. Activity feed, newsletter subscribers, and contact messages are kept only in local state.
- **Fire-and-forget Sheets logging** — Feedback/contact posts to Google Apps Script use `no-cors` mode and fail silently, so delivery to the sheet is not confirmed in the UI.
- **Configuration in code** — Firebase, EmailJS, and Apps Script configuration values are hardcoded in `app.js`; there is no `.env` setup. Review Firestore security rules and EmailJS/Apps Script access settings before sharing a live deployment, since guest names, emails, and phone numbers are stored.
- **No tests, license, or screenshots yet** — The repository currently has no test suite, no `LICENSE` file, and no screenshot/demo images.

## Author

**Muhammad Safwan Shafique** — [github.com/Safwan-shafiq](https://github.com/Safwan-shafiq)


## Royale AI Agent (demo layer, added 2026-12-23)

`ai-agent.html` (linked as **AI Agent** in the main navigation) adds an
autonomous-agent layer on top of the front-desk system:

- **Agent Control Center** — live activity feed, task queue, autonomy
  levels (Full Auto / Owner-Approve / Watch Only), simulate events.
- **Perceive → Think → Act loop** — auto-confirm bookings, WhatsApp
  check-in instructions, assign cleaning, draft review replies, pricing
  suggestions, owner alerts, guest follow-ups.
- **AI Guest Concierge** — chat that answers availability/price/booking
  questions and books into the room model.
- **AI review reply drafter, AI owner report, smart pricing panel,
  WhatsApp guest assistant preview.**

Honest status: this is a working in-browser demo layer (rule-based
intent/agent logic, demo room model, no API key). Production "fully AI"
is the next step: a FastAPI + LangGraph + Groq agent backend (key
server-side) reading/writing the same Firestore data, WhatsApp Business
Cloud API for guest messaging, scheduler for reminders/reports, and
human approval gates for pricing/refunds/review posting.
