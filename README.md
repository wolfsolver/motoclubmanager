# <img src="docs/site/motoclubmanager-logo.png" alt="MotoClubManager.App Logo" width="48" valign="middle" /> MotoClubManager.App 🏍️

> The ultimate B2B2C Multi-Tenant platform for Motorcycle Clubs, Ambassadors, and Riders. 
> Bridging the gap between club logistics (like *Spond*) and the riding experience (like *Rever*).

* **Join the community:** [https://motoclubmanager.app](https://motoclubmanager.app)
* **Not sure yet and want to play around?** Try the sandbox at [https://test.motoclubmanager.app](https://test.motoclubmanager.app) — no registration required! Open **Sign In** and use the **TEST Quick-Login** panel to explore every role in 1 click.
* **Public Documentation:**
  * [User Manual (EN)](https://motoclubmanager.app/site/user-manual-en.html) · [Manuale Utente (IT)](https://motoclubmanager.app/site/user_manual-it.html)
  * [Privacy Notice (EN)](https://motoclubmanager.app/site/privacy-en.html) · [Informativa Privacy (IT)](https://motoclubmanager.app/site/privacy-it.html)
  * [Club Onboarding Agreement Template (EN)](https://motoclubmanager.app/site/template-club-en.html) · [Template Accordo Club (IT)](https://motoclubmanager.app/site/template-club-it.html)
  * [Functional Changelog](./CHANGELOG.md)

<p align="center">
  <img src="docs/site/infographic-motoclubmanager-en.jpg" alt="MotoClubManager.App Infographic" width="100%" />
</p>

## 📖 Project Overview

**MotoClubManager.App** is a comprehensive, multi-tenant Progressive Web App (PWA) designed to solve the logistical nightmares of motorcycle club organizers, empower Moto-tourism Ambassadors to publish and monetize curated routes, and give motorcyclists a unified hub to manage club memberships, discover community-rated GPX itineraries, and join events.

Born from the real-world needs of **Riders Club Ryu (Royal Enfield Milano Nord)**, it eliminates the chaos of WhatsApp groups, manual spreadsheets, and scattered GPX files.

### 🎯 Unique Selling Proposition

* **For Clubs (B2B):** End-to-end member roster management, direct single/bulk Excel onboarding, annual renewal campaigns, unified payment batches (`PAY-YYYY-NNNN`), ephemeral QR digital membership cards, event logistics with dual fees and waitlists, pre-ride check-ins, club merchandising, and targeted in-app/Web Push broadcasts. Includes audience growth via **Follower Mode** and public teasers.
* **For Ambassadors (B2B2C):** Verified VIP profiles and public showcases for mototourism creators to publish free and **Premium** itineraries with protected GPX files, organize routes into **Bundles**, manage privacy-first Follower authorizations (**Supporters**), and track GPX download analytics.
* **For Riders (B2C):** A personal digital **Garage**, seamless multi-club switching (**Club Mode** vs. **Free Rider Mode**), cross-club digital cards and order history, community-rated GPX itineraries classified by real-world difficulty (`Rookie`, `Rider`, `Master`, `Wild`), direct navigation app export (e.g., OsmAnd+), and real-time notifications.

---

## ✨ Implemented Features

### 1. Multi-Tenant Club Architecture & Context Switching
* Independent club tenants with custom branding (logo, hex brand accent color, HQ geocoded location, website), mono-brand support, public/private visibility, and opt-in **Follower Mode**.
* Instant in-place context switching between **Club Mode** (with default club prioritization) and **Free Rider Mode**.
* Shareable direct club links and **Club QR Codes** supporting self-service *Request to Join* and *Follow* flows—even for private clubs without exposing them in public directory search.

### 2. Member Registry, Direct Onboarding & Digital QR Card
* **Compliance & Privacy-First Profiles:** Civil identity guard for club enrollment, progressive 3-threshold privacy consents with read-only consent history, and strict PII isolation (visible only to the member and their club's active Coordinators, with quick-call **SOS/ICE** and participant buttons).
* **Real-Time Effective Status & Roster Cockpit:** 
Membership status (`Active`, `In_Grace`, `Expired`, `Suspended`, `Pending`, `Follower`), progressive per-club member numbers, descriptive role titles, quick renewals, and full CSV/Excel roster export.
* **Direct Roster Provisioning:** Single-member creation and zero-dependency bulk import (`.xlsx`, `.csv`, pasted Excel rows) creating immediately `Active` pre-verified memberships with 7-day activation links, verification tracking (`user_verified`), and server-side invite re-dispatch.
* **Digital Membership Card:** Ephemeral QR code (60-minute anti-screenshot TTL, daily backend purge) with unauthenticated public graphic verification exposing zero PII when invalid.

### 3. Events, Private Rides, Friendships, Logistics & Advance Payments
* Official club events, unofficial rides, **Private invite-only personal rides**, **Coordinators-Only** organizational events, and undated **"Proposed"** (`Date TBD`) events.
* Multi-tier visibility (`Public`, `Private`, `Brand_Only`, `Members_Only`, `Soci_Only`, `Coordinators_Only`) with optional public/follower teasers (`public_teaser`) and an event **Manage Invites** modal (in the Participants/Management tab) to invite confirmed friends or club members with instant notifications.
* **Rider Friendships:** dedicated *My Friends* section in Profile to connect via **15-minute multi-scan in-person QR codes** or **7-day single-use revocable share links** (WhatsApp, email, or native share) with 1-step mutual confirmation.
* Full RSVP workflow: vehicle selection from Garage, pillion/passenger, lunch and overnight headcounts, dynamic skill-mismatch warnings, capacity limits with automatic **FIFO waitlist promotion**, and dual fee calculation (per motorcycle + per person) supporting on-site or advance payment.
* Coordinator check-in dashboard with attendance/payment filters, refund-review flags, SOS/latecomer quick-call, and 1-tap `In_Stock` merchandising handover at the meetup point.

### 4. Collaborative Itineraries, Ambassadors & Bundles
* Global repository across 4 scopes (`Private`, `Club`, `Public`, `Premium`) with composite ranking (proximity + rating + Ambassador boost), search, technical filters, GPX metadata extraction, route cloning/forking, and authenticated **protected GPX downloads** (with OsmAnd+ intent support and download analytics).
* Community ratings (1–5 stars), perceived difficulty, and reviews featuring the **Supporter** badge for authorized bundle holders.
* **Ambassador Ecosystem:** SuperAdmin-verified VIP profiles, searchable Ambassador Directory, public Showcases, **Ambassador of the Month** highlights, *Most Followed* leaderboards, and the **Ambassador Panel** to manage route **Bundles** and permanent follower authorizations.

### 5. Club Merchandising & Unified Payment Batches
* Single-line (no-cart) member shop with customizable items, self-service edit/cancel while `Requested`, and cross-club read-only order history (preserved even for expired/former members).
* 6-state order lifecycle (`Requested`, `Paid`, `Ordered`, `In_Stock`, `Delivered`, `Cancelled`) with bulk Coordinator status updates and 2-sheet `.xlsx` supplier export.
* **Unified Payment Batches (`PAY-YYYY-NNNN`):** Combine merchandising orders, annual membership renewals, and advance event fees into cumulative payment instructions displaying Club IBAN and payment details, with atomic Treasurer confirmation.

### 6. Real-Time Notification Center, Web Push & Action Alerts
* **Notification Center:** Realtime SSE-synced inbox with unread badges, deep-link routing, expiration cleanup, and multi-device state sync.
* **Web Push & Club Broadcasts:** Per-device Web Push opt-in (with iOS/Android/Desktop setup guide), granular per-type push preferences, and Coordinator-to-Member broadcasts (`Normal` / `Urgent`) targeting `Active` and `In_Grace` members.
* **Declarative Action Alerts Engine:** Server-evaluated live alerts in Home and navigation badges for open renewals, unpaid batches, pending registrations, `In_Stock` merch pickup, and incomplete profiles.

---

## 👥 Platform Roles

| Role | Scope | Key Capabilities |
| :--- | :--- | :--- |
| **Guest** | Global | Browse public clubs, counters, public/teaser events & itineraries, Ambassador directory, and verify QR membership cards. |
| **Registered** | Global | Manage profile, privacy consents & Digital Garage; author/rate/download GPX itineraries; follow clubs/Ambassadors; request club membership or creation; apply for Ambassador status. |
| **Follower** | Per-Club | Follow clubs with `accepts_followers = true` and view teasers of `Members_Only` events and `Club` itineraries in Free Rider Mode. |
| **Member** | Per-Club | Switch into Club Mode, access internal events/itineraries, show Digital QR Card, order from the Club Shop, and renew membership. |
| **Coordinator** | Per-Club | Full club administration: settings, roster onboarding/import, approvals, renewals, official & Coordinators-Only events, check-in, merch catalog/orders, payment confirmation, and broadcasts. |
| **Ambassador** | Global (VIP) | SuperAdmin-approved creator able to publish `Premium` itineraries, manage route Bundles, authorize Followers, and view GPX download analytics. |
| **SuperAdmin** | Global | Platform governance: motorcycle brands catalog, club activation/suspension, Ambassador approvals, and telemetry monitor. |

---

## 🧪 Try the TEST Sandbox (No Sign-Up Required)

Want to explore **MotoClubManager.App** as a Club Coordinator, Socio, Tesserato, Ambassador, or Free Rider?
Visit **[https://test.motoclubmanager.app](https://test.motoclubmanager.app)**, open **Sign In**, and click any of the pre-configured demo accounts in the **TEST Quick-Login** panel (or log in manually with password `TestMoto2027!`):

| Account | Name | What you can try |
| :--- | :--- | :--- |
| `coord.alfa@test.motoclub` | Marco Rossi | **Club Coordinator (Socio #1)** of *Riders Club Ryu*: manage members, approve pending requests, confirm pending merch/payment batches, run event check-ins, and send broadcasts. |
| `socio.alfa@test.motoclub` | Giulia Bianchi | **Socio (#2)** & verified **Ambassador**: access `Soci_Only` assemblies, manage Premium itineraries and Bundles, and test RSVP dietary notes. |
| `tess.alfa@test.motoclub` | Luca Verdi | **Tesserato** of *Riders Club Ryu*: view digital QR card, check non-fiscal receipts, track paid (`In_Stock`) and pending (`Requested`) merch orders, and join club events. |
| `pending.alfa@test.motoclub` | Elena Neri | **Multi-Club User**: pending enrollment on *Riders Club Ryu* + active **Coordinator** of *Ducati Riders Beta* to test multi-tenant switching. |
| `expired.alfa@test.motoclub` | Paolo Conti | **Expired Socio (#3)** on *Riders Club Ryu* + active **Tesserato** on *Ducati Riders Beta* to test renewal flows. |
| `free.rider@test.motoclub` | Sara Ferri | **Free Rider**: no club memberships yet — ideal to try the First-Logon Onboarding Wizard and public route/club discovery. |

> **Note:** The TEST sandbox is periodically reset to its clean demo dataset, so feel free to experiment freely (even destructively!).

---

## 🚀 Roadmap (Planned & Post-MVP Ideas)

* **Live Group Tracking & On-Road Safety:** Ephemeral live GPS tracking with per-ride marshal roles (*Apripista*, *Staffetta*, *Scopa*), **Rubber-Band** separation alerts, manual **SOS** broadcasts, and **Zello PTT** radio deep links.
* **Automated RSVP Nudges & Self Check-In:** Scheduled RSVP deadline reminders and geofenced / QR event check-in.
* **Social & Club Communication (Post-MVP):** 1:1 Rider Friendships with private invite-only / hybrid *Club + Friends* unofficial rides, plus tenant-isolated Club Chat & Coordinator channels.
* **Digital Garage Pro & Online Payments (Post-MVP):** Maintenance/deadline reminders (MOT, tax, insurance), odometer tracking, gamification achievements, in-app Stripe/PayPal checkout, and multilingual transactional email templates.

---

## 🙏 Third-Party Services & Attributions

MotoClubManager.App relies on the following external services and open-source mapping/data libraries (also credited in-app under **Profile → Credits**):

* **[OpenStreetMap](https://www.openstreetmap.org/copyright)** — Interactive map tiles and geographic data provided by OpenStreetMap contributors (ODbL license).
* **[Leaflet](https://leafletjs.com)** — Open-source JavaScript library powering interactive maps across Events, Itineraries, and Places.
* **[Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster)** — Open-source marker clustering and spiderfy plugin for Leaflet maps.
* **[Photon (Komoot)](https://photon.komoot.io)** — Search-as-you-type geocoding autocomplete powered by OpenStreetMap data.
* **[Nominatim](https://nominatim.openstreetmap.org)** — OpenStreetMap geocoding service used as an automatic fallback.
* **[Open-Meteo](https://open-meteo.com)** — Free DEM elevation data for automatic altitude detection on Places.
* **[OSRM (Open Source Routing Machine)](https://project-osrm.org)** — Open-source road routing engine used to draw road-snapped route polylines on the waypoints mini-map and estimate realistic travel durations between stops.
* **[Cloudflare Workers](https://workers.cloudflare.com)** — Serverless relay used for encrypted Web Push notification delivery.
* **[GitHub Pages](https://pages.github.com)** — Static web hosting for the PWA frontend and official site.

---
