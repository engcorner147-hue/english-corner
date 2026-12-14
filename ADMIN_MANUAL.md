# Admin Guide — AITECE 147 English Corner Sign-up

**App URL:** `https://engcorner147-hue.github.io/english-corner/`

This guide is for the English Corner coordinator and any co-admins. It assumes you already have a registered account with `isAdmin: true` set in Firestore.

---

## What an admin can do

An admin sees everything a volunteer sees, **plus** an **Admin** tab with these powers:

- Book a shift on behalf of any volunteer
- Delete any shift (not just your own)
- View every volunteer's full registration details
- Export the full volunteer list to a CSV file
- Promote or demote other admins

---

## 1. Sign in and open the Admin tab

1. Go to the app URL. Sign in with your admin email and password.
2. Click the **Admin** tab (purple, far right of the tab row). If you don't see it, your account isn't flagged as admin — see "Become an admin" at the bottom of this guide.

---

## 2. Add a shift for a volunteer

Use this when a volunteer can't sign up themselves (e.g. they phoned you, or they're new and haven't registered yet… wait, they need an account first — see note below).

1. Admin tab → **"Add a shift for someone"** card.
2. Pick the volunteer from the dropdown.
3. Pick date (month + day) and time (start + end).
4. Click **Add shift**.

**Note:** The volunteer must already have a registered account in the app. If they don't, ask them to register first at the app URL, or create the account with their details and tell them the password.

---

## 3. See all volunteers 查看所有義工

Admin tab → **"All volunteers"** card.

Each row shows: name, phone, email, languages (short codes), skills (short codes), emergency contact, number of shifts, admin toggle, and a **Details** button.

### View full details

Click **Details** on any row. A pop-up shows every field that volunteer filled in:

- Personal Info (including HKID prefix, Chinese name, preferred name)
- Language Skills at each level
- Skills & Services (full names + "Other" text)
- Availability (participation type, preferred days, time slots, start date)
- Emergency Contact (name, relationship, phone)
- Declaration (signature + signature date)
- All shifts they've signed up for
- Join date + last profile update

Click **×** or anywhere outside the pop-up to close it.

---

## 4. Export volunteers to CSV 匯出義工名單

1. Admin tab → **"All volunteers"** card.
2. Top-right: click **Export CSV**.
3. A file named `english-corner-volunteers-YYYY-MM-DD.csv` downloads.
4. Open in Excel or Google Sheets. Every registration field is a column, including Chinese names (UTF-8 is preserved).

Use this for backups, printing rosters, or sharing lists with AITECE management.

---

## 5. See all sign-ups

Admin tab → **"All sign-ups"** card.

- **Show:** dropdown lets you filter Upcoming only vs All sign-ups.
- Each row shows: date, time, volunteer, phone, and a **Delete** button.
- Click **Delete** to remove any shift (for any reason — cancellations, duplicates, no-shows).

---

## 6. Promote or demote an admin

Admin tab → **"All volunteers"** card → in the **Admin** column, tick or untick the checkbox beside their name.

- Tick to make them admin.
- Untick to demote back to volunteer.
- You cannot un-admin yourself (prevents lock-out). To step down, promote someone else first and ask them to demote you.

---

## 7. Common tasks

### A volunteer can't sign in

Tell them to use **"Forgot password?"** on the sign-in screen. Firebase emails the reset link. If they never received an account confirmation at all, they probably never completed registration — have them use **"Register here"**.

### A volunteer wants to delete their account

Firebase doesn't allow web code to delete auth accounts (safety feature). You handle this from the Firebase Console:

1. Firebase Console → **Authentication → Users** → find them → three-dot menu → **Delete account**.
2. Firebase Console → **Firestore → Data → profiles** → delete their profile document.
3. Optionally delete their past sign-ups in **signups**.

### Change the sign-up window or shift hours

Edit `index.html` in the GitHub repo:

- `MAX_WEEKS_AHEAD = 4` — how many weeks ahead volunteers can book (currently 4, so this week + 4 more = 5 weeks total).
- `HOURS = [11,12,13,14,15,16,17]` — the hour slots (currently 11 AM to 6 PM).

Commit the change; GitHub Pages redeploys in about a minute.

---

## 8. Become an admin (first-time setup)

You need to do this once when the app is first deployed:

1. Register as a regular volunteer at the app URL (fill in the full form).
2. Go to Firebase Console → **Firestore Database → Data → profiles**.
3. Click your document (your userId).
4. Find the field `isAdmin` → click the pencil to edit.
5. Change the value from `false` to `true`.
6. Save (**Update**).
7. Reload the app in your browser. The **Admin** tab appears.

After that, you can promote others from the app itself — no console needed.

---

## 9. Troubleshooting

**Admin tab not showing** — your `isAdmin` isn't `true` in Firestore. Check the field, or ask another admin to toggle you on from the Admin tab.

**CSV opens with garbled Chinese in Excel** — Excel didn't detect UTF-8. The file includes a BOM so modern Excel should handle it. If it doesn't, open the CSV with Google Sheets instead (always UTF-8) or import into Excel via Data → From Text and pick UTF-8.

**"Could not update" when flipping admin toggle** — usually a Firestore rules issue. Check that `firestore.rules` is published in Firebase Console → Firestore → Rules. The current rules only let existing admins change other profiles.

**App stuck on "Loading…"** — hard refresh the page (Ctrl+Shift+R on Windows/Chromebook, Cmd+Shift+R on Mac). If still broken, check the browser console (F12 → Console tab) for red errors and send them to the maintainer.

---

*AITECE 147 English Corner · 九龍廟街 147 號*
