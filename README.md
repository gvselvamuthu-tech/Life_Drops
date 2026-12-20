# LifeDrops – One Drop. One Life.

LifeDrops is a responsive, frontend-only blood donation coordination web app that connects **blood donors, receivers and volunteers** so people can find blood support faster.

> LifeDrops is a coordination platform. Final donor eligibility, blood compatibility and transfusion decisions must always be confirmed by a qualified medical professional or licensed blood bank.

## Live Demo

- **App:** https://life-drops-one.vercel.app/
- **Repository:** https://github.com/gvselvamuthu-tech/Life_Drops

## Pages

| Page | What it does |
| --- | --- |
| `index.html` | Landing page with donor / receiver entry points and medical safety notice |
| `donor.html` | Donor registration with 90-day cooldown check, health screening, optional certificate upload and blood-need notifications |
| `receiver.html` | Create a blood request (units, urgency, hospital details) |
| `find.html` | Search eligible donors by blood group and area, estimate distance with your location, and browse active requests |
| `volunteers.html` | Volunteer registration, live statistics, stored data tables, JSON export and clear-data tools |
| `admin.html` | Demo admin dashboard: review donor details, verify / reject certificates, delete records, switch accounts |

## Features

- **Donor registration** with validation (age 18+, phone format), preferred contact, availability and consent
- **90-day cooldown** automatically applied from the last donation date
- **Health screening** – flagged donors are hidden from public search until reviewed, with details visible only in admin
- **Medical certificate upload** (image or PDF, up to 2 MB) with preview and admin verify / reject status
- **Optional location sharing** for approximate distance (Haversine) on the Find Donor page
- **Blood requests** with urgency levels; matching, non-flagged donors generate in-app notifications
- **Notifications** with unread badge in the navigation and mark-as-read
- **Admin dashboard** with two demo accounts, statistics, donor detail panel and record management
- **Data store tools** – download all stored data as JSON, clear local data
- Responsive layout with mobile navigation, safe HTML escaping, inline SVG favicon

## Tech Stack

- HTML5, CSS3 (custom properties, grid, responsive media queries)
- Vanilla JavaScript (no framework, no build step)
- Browser `localStorage` / `sessionStorage`
- Zero-dependency Node static server for local preview
- Deployed on Vercel

## Run Locally

```bash
npm run preview
# open http://localhost:4173
```

Or simply open `index.html` in a browser, or use any static server / VS Code Live Server.

## Demo Admin Accounts

| User ID | Password | Role |
| --- | --- | --- |
| `admin123` | `LifeDrops2026!` | Super Admin (Full Access) |
| `volunteer_admin` | `Volunteer2026!` | Volunteer Coordinator (Limited Access) |

These credentials are hard-coded for demo purposes only and are **not secure**.

## Data & Privacy Notes

- All data is stored **only in the current browser** (`localStorage`). Nothing is sent to a server, and clearing browser data removes it.
- Certificates are stored as base64 data URLs in `localStorage` and are limited to 2 MB each. If browser storage is full, the app shows a clear error instead of failing silently.
- The AI certificate summary button needs `window.LIFEDROPS_CLAUDE_API_KEY` to be set; without it the app shows a manual-review fallback. Never put a production API key in frontend code.
- This is a demo/prototype. Production use requires a secure backend, real authentication, encrypted storage and medical verification workflows.

## Project Structure

```
life drops/
├── index.html          # Home
├── donor.html          # Donor registration + notifications
├── receiver.html       # Blood request form
├── find.html           # Find donors + active requests
├── volunteers.html     # Volunteer form + data store
├── admin.html          # Admin dashboard
├── css/style.css       # All styles
├── js/app.js           # All application logic
├── scripts/preview.js  # Local preview server (npm run preview)
└── package.json
```

## Author

**Selvamuthu V** – B.Tech Information Technology, Excel Engineering College
GitHub: https://github.com/gvselvamuthu-tech
