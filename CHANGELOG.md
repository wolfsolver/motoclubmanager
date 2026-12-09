# Functional Changelog — MotoClubManager.App

This document tracks user-facing features, usability improvements, and documentation updates released on **MotoClubManager.App**.

---

## December 2026

### Public Documentation & Club Onboarding
* **Unified Dual-Mode Public Site:** Updated the public presentation pages (`/site/`) and User Manuals (IT & EN) to match the app's **Daylight Road** (Light) and **Tactical Asphalt** (Dark) visual theme with automatic theme synchronization.
* **Club Onboarding Agreement Acknowledgement:** Added a direct link to the localized Club Onboarding Agreement Template and a mandatory confirmation checkbox in both the *Request Club Creation* and *Claim Ownership* forms.
* **Complete User Manual Overhaul:** Rewritten User Manual (IT & EN) reflecting the current Dual-Shell navigation (Mobile TopBar + Context Switcher Popover + Profile Hub, Desktop persistent sidebar), onboarding wizard, font size scaling, event creation wizard, unified payments, and GDPR privacy tools.
* **Legal Notice Updates:** Updated Privacy Notice and Club Onboarding Agreement Template notes to indicate that formal legal review is currently in progress.

### Usability & First-Time Experience
* **Persistent Brand & Context Top Banner:** Extended the top-level app banner to production with inverted high-contrast Club color tinting (dark club tint with light text in Light Mode; light club tint with dark text in Dark Mode) and fixed yellow-and-black high-contrast styling in the Test sandbox.
* **First-Logon Onboarding Wizard:** Introduced a guided welcome flow on first login to help new riders set up their profile, riding experience level, bike in the Digital Garage, and preferred Club or Free Rider mode.
* **Global Font Size Scaling:** Added an accessible font-size selector in the personal area so riders can adjust text readability across the entire app on both mobile and desktop.

### Events & Community Proposals
* **Event Creation Wizard & Riding Metrics:** Redesigned event creation into a step-by-step wizard with clearer organization and riding metrics tracking (distance, duration, difficulty).
* **Public Event Proposals for Unclaimed Clubs:** Allowed riders to propose public rides associated with unclaimed historical clubs, with moderation and official club claim workflows.

### Official Domain & Test Sandbox
* **Dedicated Production & Test Environments:** Completed migration to the official `motoclubmanager.app` domain with a dedicated `/site/` documentation hub and a separate `test.motoclubmanager.app` sandbox environment.

### Privacy, Payments & Event Logistics
* **Official Club Event Payments:** Enabled advance and on-site payment workflows for official club events, integrated into the club's unified payment batches (`PAY-YYYY-NNNN`) and coordinator check-in cockpit.
* **Privacy Consents & Personal Audit History:** Added progressive privacy consents, direct links to the localized Privacy Notice, and a personal read-only consent history inside the user profile.
* **Proposed Events (`Date TBD`):** Added support for proposing future rides without a confirmed date yet, allowing clubs and riders to gauge interest before locking in the calendar.

---

## November 2026

* **Unified Payments, Renewals & Direct Member Onboarding:** Introduced cumulative payment batches, annual renewal campaigns with grace period notices, single/bulk Excel member import with activation links, and non-fiscal PDF receipts.
* **iOS Geolocation & PWA Navigation Polish:** Improved GPS permission handling on iOS, club HQ fallback coordinates, browser/PWA back-gesture navigation, and double-back exit confirmation.
* **Itinerary & Event Experience Upgrades:** Fullscreen itinerary viewer/editor, distance + rating composite ranking, event-to-itinerary linking, and enhanced RSVP filters.
