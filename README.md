# AITECE 147 English Corner — Volunteer Sign-up

A web app for AITECE 147 English Corner volunteers to register, sign up for shifts, and for coordinators to manage the roster.

**Live URL:** `https://engcorner147-hue.github.io/english-corner/` *(once deployed)*

## What it does

**For volunteers:**
- Bilingual registration form (English + Traditional Chinese) with Privacy Notice and consent.
- Sign in with your own email and password.
- Sign up for one-hour shifts, 11 AM to 6 PM, seven days a week. Sign-ups open 5 weeks ahead.
- Dashboard with a weekly grid showing total people covering each hour (volunteers + managers present that day), color-coded. Volunteers see counts only — not names.
- See which centre managers (e.g. Sofia, Flora) are present each day.
- Coverage-by-day table breaks out Managers / Volunteers / Total per day.
- Edit own profile and manage own sign-ups.

**For admins (coordinators):**
- See volunteer names on the dashboard grid and in Coverage by day (hidden from regular volunteers).
- Track which managers are covering each day — tick named managers on each date.
- Add and remove managers from the list (defaults to empty; add Sofia, Flora, etc.).
- View every volunteer's complete registration details.
- Export all volunteer data to CSV (UTF-8, Chinese characters preserved).
- Add shifts for any volunteer; delete any shift.
- Manually create accounts for volunteers from paper forms — enter their details, set an initial password, and share credentials by WhatsApp.
- Promote or demote other admins (all admins have the same authority).
- Filter the volunteer list by role (Volunteers / Admins / Everyone).

## Privacy & data

- Volunteers see a bilingual Privacy Notice on the registration form and must tick a consent box before submitting.
- Data stored in Google Firebase, Hong Kong region (asia-east2) — stays within HK data jurisdiction.
- Admins can delete any account on request (Hong Kong PDPO compliance).
- Volunteer names are visible only to admins (volunteers see counts on the dashboard).
- See `ADMIN_MANUAL.md` → "Data Privacy & Security" for the coordinator's responsibilities.

## Tech

- **Frontend:** single static HTML file (`index.html`). No build step.
- **Auth + database:** Firebase (Email/Password auth, Firestore).
- **Hosting:** GitHub Pages (free, public repo).
- **Cost:** zero. Firebase Spark plan and GitHub Pages both have free tiers that cover this app many times over.

## Firestore collections

- `profiles` — one doc per user; the full registration form plus `isAdmin` flag.
- `signups` — one doc per shift sign-up (volunteer × date × hour range).
- `managers` — one doc per named manager (Sofia, Flora, …).
- `managerSchedule` — one doc per date; stores `names: [...]` of managers present.

## Files

- `index.html` — the whole app (HTML, CSS, JS inline).
- `firestore.rules` — Firestore security rules. Paste into Firebase Console → Firestore → Rules.
- `SETUP.md` — one-time setup: create Firebase project, deploy to GitHub Pages.
- `VOLUNTEER_MANUAL.md` — guide for volunteers.
- `ADMIN_MANUAL.md` — guide for the coordinator and co-admins.
- `Volunteer_Registration_Form.pdf` — printable paper version of the registration form.

## Getting started

- **Setting it up for the first time?** → `SETUP.md`
- **Using the app as a volunteer?** → `VOLUNTEER_MANUAL.md`
- **Managing the app as an admin?** → `ADMIN_MANUAL.md`

## Contact

Maintained by Karen Lam (AITECE 147 volunteer). Report issues by messaging the maintainer.
