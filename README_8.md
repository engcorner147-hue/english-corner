# AITECE 147 English Corner — Volunteer Sign-up

A web app for AITECE 147 English Corner volunteers to register, sign up for shifts, and for coordinators to manage the roster.

**Live URL:** `https://tovilam.github.io/english-corner/` *(once deployed)*

## What it does

- Volunteers register with name, contact, languages, skills, availability, and emergency contact.
- Each volunteer signs in with their own email and password.
- Shift sign-up: one-hour blocks, 11 AM to 6 PM, seven days a week. Sign-ups open 5 weeks ahead.
- Dashboard: weekly grid shows who's covering what, color-coded by coverage level.
- Admin panel: coordinator can add or delete any shift, view all volunteer details, and promote other admins.

## Tech

- **Frontend:** single static HTML file (`index.html`). No build step.
- **Auth + database:** Firebase (Email/Password auth, Firestore).
- **Hosting:** GitHub Pages (free, public repo).
- **Cost:** zero. Firebase Spark plan and GitHub Pages both have free tiers that cover this app many times over.

## Files

- `index.html` — the whole app (HTML, CSS, JS inline).
- `firestore.rules` — Firestore security rules. Paste into Firebase Console → Firestore → Rules.
- `SETUP.md` — one-time setup: create Firebase project, deploy to GitHub Pages.
- `USER_MANUAL.md` — for volunteers and admins using the app day-to-day.
- `Volunteer_Registration_Form.pdf` — printable paper version of the registration form.

## Getting started

- **Setting it up for the first time?** → `SETUP.md`
- **Using the app?** → `USER_MANUAL.md`

## Contact

Maintained by Karen Lam (AITECE 147 volunteer). Report issues by messaging the maintainer.
