# Admin Guide — AITECE 147 English Corner Sign-up

**App URL:** `https://engcorner147-hue.github.io/english-corner/`

This guide is for the English Corner coordinator and any co-admins. It assumes you already have a registered account with `isAdmin: true` set in Firestore.

---

## What an admin can do

An admin sees everything a volunteer sees, **plus** an **Admin** tab with these powers:

- **See volunteer names** on the dashboard grid and in Coverage by day. Regular volunteers see counts only, no names.
- **Manage centre managers** — maintain a list of manager names (e.g. Sofia, Flora) and tick which manager(s) are covering each day.
- **Create accounts manually** for volunteers who filled paper forms (set their initial password).
- **Create no-email accounts** for non-tech volunteers (they log in with a Login ID + phone number instead of email).
- **Book a shift** on behalf of any volunteer.
- **Delete any shift** (not just your own).
- **View every volunteer's full registration details.**
- **Export the full volunteer list to CSV.**
- **Filter the volunteers list** by role (Volunteers / Admins / Everyone).
- **Promote or demote** other admins (anyone can be made admin, with identical authority).

> 📝 **Note:** There are no admin tiers. Everyone with `isAdmin: true` has the same power. If you promote someone to admin, they can also demote you. See Section 9.

> 📝 **Note:** When signed in as admin, the **My profile** tab is hidden. To edit your own profile, use Firebase Console → Firestore → `profiles` → your document. If this gets annoying, ask the maintainer to add an in-app "edit my own profile" button.

---

## 1. Sign in and open the Admin tab

1. Go to the app URL. Sign in with your admin email and password.
2. Click the **Admin** tab (purple, far right of the tab row).

> ⚠️ **Reminder:** If you don't see the Admin tab, your account isn't flagged as admin. See "Become an admin" at the bottom of this guide.

---

## 2. Manage the manager list 經理清單

Set this up once when the app is first deployed. Add names like **Sofia** and **Flora**.

1. Admin tab → **Managers 經理** card.
2. Type a name in the "New manager name" field (e.g. `Sofia`) → **Add**.
3. Repeat for each manager. They now appear as checkboxes on the Dashboard managers row.

### Remove a manager

Click **Remove** next to their name. Past records of days where they were marked present remain in Firestore, but the checkbox won't appear anymore.

> 📝 **Note:** Only names stored here appear as checkboxes. If you want to track a new person, add them here first.

---

## 3. Mark which managers are present each day

1. Admin tab → make sure you're set up (Section 2) → go to the **Dashboard** tab.
2. The **Managers 經理** row at the top of the grid shows a checkbox for each manager, for each day of the week.
3. Tick Sofia on Mon, Flora on Tue, both on Sat — whatever matches the schedule.
4. Changes save instantly.

Use the ← → arrows to set the schedule for future weeks (up to 5 weeks ahead).

Volunteers see the resulting names (read-only) when they open the Dashboard.

### How manager counts affect the grid

Each hour cell shows **total people covering**: volunteers signed up for that hour + managers present that day.

Example: if Sofia and Flora are both ticked for Saturday, every hour on Saturday starts with a count of 2 (green). If Karen L. then signs up to volunteer 11am–6pm, those hours become 3 (dark green).

The **Coverage by day** table below the grid breaks this down explicitly:
- **Managers** column — how many managers (with names listed underneath)
- **Volunteers** column — unique volunteer count
- **Total** — managers + volunteers
- **Names** — volunteer names with their time ranges (admin-only column)

---

## 4. Add a volunteer manually 手動新增義工

Use this for volunteers who filled a paper registration form, **or who don't use email** (non-tech-savvy — see "No-email volunteers" below).

> ⚠️ **Privacy reminder:** Only use this flow for volunteers whose paper form is **signed**. The signed paper form is the volunteer's consent for you to enter their data. If the paper form is unsigned, go back to the volunteer to sign it first.

1. Admin tab → **"Add a volunteer manually"** card → click **+ Add volunteer**.
2. A pop-up opens with the full 5-section registration form.
3. Type in everything from the paper form.
4. **Email / Login ID** — see the two cases below.
5. **Initial Password 初始密碼**:
   - Either type one you'll remember (for non-tech volunteers, use their phone number as the password so it's easy to remember)
   - Or click **Generate** for a random secure 10-character password
   - As a shortcut: the password field auto-fills from the phone number as you type; override if needed.
6. Click **Create account 建立帳戶**.

A success screen shows the login (email or Login ID), password, and app URL — plus a **Copy credentials** button. Share with them via WhatsApp or SMS.

### Case A: Volunteer has an email

Fill in the **Email** field. Leave the **Login ID** auto-filled (it won't be used). The volunteer logs in with their email.

### Case B: No-email / non-tech volunteer

**Leave the Email field blank.** The **Login ID** field is auto-filled from their name (e.g. "Mary Chan" → `mary-chan`); edit it if you want. The volunteer logs in with this Login ID + the password you set.

- Password tip: use their phone number — easy to remember, no email needed to recover.
- The success screen will label it **Login ID** instead of Email so you know what to tell them.

> ⚠️ **Reminder — no email = no password reset email.** If a no-email volunteer forgets their password, the **"Forgot password?"** button won't work for them. You (admin) reset it manually in Firebase Console → Authentication → Users → find them (their "email" will end in `@no-email.aitece-ec.invalid`) → three-dot menu → Reset password… or Set password.

> ⚠️ **Reminder:** For volunteers who DO have email, tell them to change the password after first login via "Forgot password?" on the sign-in screen.

> ⚠️ **Important:** The volunteer's email OR Login ID must be unique in Firebase Auth. If a collision happens, you'll get "Email already in use" — try a different Login ID (e.g. add a number: `mary-chan-2`).

> 📝 **Note:** The app uses a secondary Firebase instance in the background so you stay signed in as admin. You won't be logged out when creating the account.

---

## 5. Add a shift for an existing volunteer

Use this when a volunteer who already has an account tells you by phone or in person that they can cover a shift.

1. Admin tab → **"Add a shift for someone"** card.
2. Pick the volunteer from the dropdown. (Admins don't appear here — only actual volunteers.)
3. Pick date and time.
4. Click **Add shift**.

> 📝 **Note:** The volunteer must already have a registered account. If they don't, create one first using Section 4 above.

---

## 6. See all volunteers 查看所有義工

Admin tab → **"All volunteers"** card.

A **Show** dropdown at the top-right lets you switch between:
- **Volunteers only** (default) — hides admins
- **Admins only** — for managing admin promotions/demotions
- **Everyone**

Each row shows: name, phone, email, languages (short codes), skills (short codes), emergency contact, number of shifts, admin toggle, and a **Details** button.

### View full details

Click **Details** on any row. A pop-up shows every field that volunteer filled in — personal info, all language levels, all skills, availability, emergency contact, declaration, shifts signed up for, join date.

Click **×** or anywhere outside the pop-up to close it.

---

## 7. Export to CSV 匯出 CSV

1. Admin tab → **"All volunteers"** card.
2. Set the **Show** filter to what you want to export (Volunteers only / Admins only / Everyone).
3. Top-right corner: click **Export CSV**.
4. A file named `english-corner-volunteers-YYYY-MM-DD.csv` downloads with every field as columns.

> 📝 **Note:** The file uses UTF-8 with BOM so Excel opens Chinese characters properly. If Chinese shows as gibberish in older Excel, open the CSV with Google Sheets instead.

---

## 8. See and manage all sign-ups 查看所有當值紀錄

Admin tab → **"All sign-ups"** card.

- **Show:** dropdown lets you filter Upcoming only vs All sign-ups.
- Each row shows: date, time, volunteer, phone, and a **Delete** button.

> ⚠️ **Reminder:** Deletes are permanent — no undo. Double-check before clicking.

---

## 9. Promote or demote an admin 升任/移除管理員

Admin tab → **"All volunteers"** card → set **Show** to Admins or Everyone → in the **Admin** column, tick or untick the checkbox beside their name.

- ✓ Tick → they become admin immediately with the same powers as you.
- ☐ Untick → demoted back to regular volunteer.

> ⚠️ **Reminder — anti-lockout safety:** You cannot un-admin yourself. The checkbox beside your own name is disabled. To step down, promote someone else first, then ask them to demote you.

> ⚠️ **Reminder — same authority:** There are no admin tiers. Any admin you promote can see all data, delete anyone's sign-ups, and demote any other admin (including you). Only promote people you fully trust.

---

## 10. Common tasks & scenarios

### A volunteer can't sign in

Direct them to the **"Forgot password?"** link on the sign-in screen. Firebase emails the reset link.

If they never registered at all → have them use **"Register here"** OR create their account for them (Section 4).

### A volunteer wants to delete their account

Firebase Auth deletions must be done from the Firebase Console (for safety):

1. Firebase Console → **Authentication → Users** → find them → three-dot menu → **Delete account**.
2. Firestore Console → **Data → profiles** → delete their profile document.
3. Optionally delete their past sign-ups in **Data → signups**.

> ⚠️ **Reminder:** Once deleted, their history is gone. If you only want to pause a volunteer, don't delete them — just leave their account alone.

### A volunteer's email changed

You can't change the email from inside the app. Use Firebase Console:

1. **Authentication → Users** → find them → three-dot menu → **Edit email**.
2. Then in **Firestore → profiles → their doc** → edit the `email` field to match.

### Changing the sign-up window or shift hours

Edit `index.html` in the GitHub repo:

- `MAX_WEEKS_AHEAD = 4` — how many weeks ahead volunteers can book (currently 4, so this week + 4 more = 5 weeks total).
- `HOURS = [11,12,13,14,15,16,17]` — the hour slots (currently 11 AM to 6 PM).

Commit the change; GitHub Pages redeploys in about a minute.

---

## 11. Become an admin (first-time setup)

Do this once when the app is first deployed:

1. Register as a regular volunteer at the app URL (fill in the full form), **OR** sign in with the Firebase-console-created account.
2. Go to Firebase Console → **Firestore Database → Data → profiles**.
3. Click your document (your userId).
4. Find the field `isAdmin` → click the pencil to edit.
5. Change the value from `false` to `true`.
6. Save (**Update**).
7. Reload the app in your browser. The **Admin** tab appears.

After that, you can promote others from the app itself — no console needed.

---

## 12. Troubleshooting

**Admin tab not showing** → your `isAdmin` isn't `true` in Firestore. Check the field, or ask another admin to toggle you on.

**CSV opens with garbled Chinese in Excel** → Excel didn't detect UTF-8. The file includes a BOM so modern Excel should handle it. If it doesn't, open the CSV with Google Sheets instead.

**"Could not update" when flipping admin toggle** → usually a Firestore rules issue. Check that the latest `firestore.rules` is published.

**Manager checkbox won't save** → most likely the Firestore rules don't include the `managers` or `managerSchedule` collections yet. Re-paste the latest `firestore.rules` into Firebase Console → Firestore → Rules → **Publish**.

**"Email already in use" when adding volunteer manually** → that email has an account already. Use a different email, or delete the existing account in Firebase Console → Authentication → Users first.

**App stuck on "Loading…"** → hard refresh (Ctrl+Shift+R on Windows/Chromebook, Cmd+Shift+R on Mac).

**"Setup needed" yellow banner** → the `firebaseConfig` in `index.html` is still the placeholder. Edit the file in GitHub, paste your real Firebase config, commit.

**Login fails with "unauthorized domain"** → your GitHub Pages URL isn't in Firebase's authorized domains list. Firebase Console → Authentication → Settings → Authorized domains → add `engcorner147-hue.github.io`.

---

## Data Privacy & Security — your responsibilities as admin

Volunteers trust you with their personal data (phone, email, HKID prefix, emergency contact). Treat it accordingly.

- ⚠️ **Don't share CSV exports widely.** Keep them for AITECE coordination use only. Delete old exports from your devices.
- ⚠️ **Don't share screenshots of volunteer details** in public chats or on social media.
- ⚠️ **Secure your admin account.** Use a strong, unique password. Turn on 2FA on the Google account tied to Firebase.
- ⚠️ **Delete data on request.** If a volunteer asks to be removed, do it promptly (Section 10 → "A volunteer wants to delete their account"). PDPO gives them this right.
- 📝 **Data is stored in Google Firebase, Hong Kong region (asia-east2).** This stays within HK data jurisdiction.
- 📝 **The Privacy Notice** on the registration form tells volunteers what you'll do with their data. Don't use their data for anything outside what the notice promises.
- 📝 **Password handling.** When you create accounts from paper forms, share the initial password privately (direct WhatsApp, not group chat). Remind the volunteer to change it.
- 📝 **Only promote trusted people to admin.** Admins see everything. Review the admin list every so often (Show: Admins only).

If AITECE ever faces a data incident (leaked spreadsheet, lost device with admin access), act fast:
1. Change the Firebase admin password and Google account password.
2. Audit the admin list and remove anyone you don't recognize.
3. Notify affected volunteers.
4. For a serious breach, HK PDPO expects notification to the PCPD (Privacy Commissioner for Personal Data).

---

## Reminders at a glance

- ⚠️ No admin tiers — promote with care. A new admin can demote you.
- ⚠️ You cannot un-admin yourself. Always keep at least one admin who isn't you, in case you lose access.
- ⚠️ Deletes (shifts, accounts) are permanent. No undo.
- ⚠️ Changing initial password is on the volunteer — remind them.
- ⚠️ Paper-form email must be unique in Firebase.
- ⚠️ Paper form must be **signed** before admin creates the account from it.
- ⚠️ Don't share volunteer data outside AITECE coordination.
- 📝 CSV export is your backup — do one before big changes.
- 📝 Shift hours and sign-up window are editable in `index.html`.
- 📝 Data stays in Hong Kong (Firebase asia-east2 region).
- 📝 Manager names in the Managers 經理 card show up as checkboxes on the Dashboard.
- 📝 The My profile tab is hidden for admin — edit your own profile in Firebase Console.

---

*AITECE 147 English Corner · 九龍廟街 147 號*
