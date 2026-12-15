# Admin Guide — AITECE 147 English Corner Sign-up

**App URL:** `https://engcorner147-hue.github.io/english-corner/`

This guide is for the English Corner coordinator and any co-admins. It assumes you already have a registered account with `isAdmin: true` set in Firestore.

---

## What an admin can do

An admin sees everything a volunteer sees, **plus** an **Admin** tab with these powers:

- **See volunteer names on the dashboard grid and in Coverage by day.** Regular volunteers see counts only, no names — admin is the only role that sees who's covering each shift.
- **Create accounts manually** for volunteers who filled paper forms (set their initial password)
- **Book a shift** on behalf of any volunteer
- **Delete any shift** (not just your own)
- **View every volunteer's full registration details**
- **Export the full volunteer list to CSV**
- **Promote or demote** other admins (anyone can be made admin, with identical authority)

> 📝 **Note:** There are no admin tiers. Everyone with `isAdmin: true` has the same power. If you promote someone to admin, they can also demote you. See Section 7.

---

## 1. Sign in and open the Admin tab

1. Go to the app URL. Sign in with your admin email and password.
2. Click the **Admin** tab (purple, far right of the tab row).

> ⚠️ **Reminder:** If you don't see the Admin tab, your account isn't flagged as admin. See "Become an admin" at the bottom of this guide.

---

## 2. Add a volunteer manually (from paper form) 手動新增義工

Use this for volunteers who filled a paper registration form.

> ⚠️ **Privacy reminder:** Only use this flow for volunteers whose paper form is **signed**. The signed paper form is the volunteer's consent for you to enter their data into the system. If the paper form is unsigned, go back to the volunteer to sign it first.
>
> The in-app Privacy Notice checkbox is pre-ticked in this flow because the paper signature covers the consent. Don't submit if there's no signature.

1. Admin tab → top card **"Add a volunteer manually"** → click **+ Add volunteer from paper form**.
2. A pop-up opens with the full 5-section registration form.
3. Type in everything from the paper form:
   - Personal Info (name, Chinese name, phone, email, HKID prefix)
   - Language Skills (pick a level for each language)
   - Skills & Services (tick what they said they can do)
   - Availability (participation type, days, time slots, start date)
   - Emergency Contact & Signature
4. At the bottom, set an **Initial Password 初始密碼**:
   - Either type one you'll remember
   - Or click **Generate** for a random secure 10-character password
5. Click **Create account 建立帳戶**.

A success screen shows:
- The volunteer's **email** (their login)
- The **password** you set
- The **app URL**
- A **Copy credentials** button

**Share with the volunteer by WhatsApp or SMS.**

> ⚠️ **Reminder:** Remind them to change the password after first login via **"Forgot password?"** on the sign-in screen. The system doesn't force this automatically.

> ⚠️ **Important:** The volunteer's email must be unique. Firebase will reject it if someone already registered with that email. If they don't have one, use a placeholder email they can later change (ask a co-admin to swap it in Firebase Console).

> 📝 **Note:** Behind the scenes the app uses a secondary Firebase instance so you stay signed in as admin. You won't be logged out when creating the account.

---

## 3. Add a shift for an existing volunteer

Use this when a volunteer who already has an account tells you by phone or in person that they can cover a shift.

1. Admin tab → **"Add a shift for someone"** card.
2. Pick the volunteer from the dropdown.
3. Pick date and time (month/day + start/end hours).
4. Click **Add shift**.

> 📝 **Note:** The volunteer must already have a registered account. If they don't, create one first using Section 2 above.

---

## 4. See all volunteers 查看所有義工

Admin tab → **"All volunteers"** card.

Each row shows: name, phone, email, languages (short codes), skills (short codes), emergency contact, number of shifts, admin toggle, and a **Details** button.

### View full details

Click **Details** on any row. A pop-up shows every field that volunteer filled in:

- Personal Info (including HKID prefix, Chinese name, preferred name)
- Language Skills at each level (full labels)
- Skills & Services (full names + "Other" text)
- Availability (participation type, preferred days, time slots, start date)
- Emergency Contact (name, relationship, phone)
- Declaration (signature + signature date)
- All shifts they've signed up for
- Join date + last profile update

Click **×** or anywhere outside the pop-up to close it.

---

## 5. Export all volunteers to CSV 匯出義工名單

1. Admin tab → **"All volunteers"** card.
2. Top-right corner: click **Export CSV**.
3. A file named `english-corner-volunteers-YYYY-MM-DD.csv` downloads.

Every registration field is a column, including Chinese names. Use this for:

- Backups
- Printing rosters
- Sharing with AITECE management
- Importing into another system

> 📝 **Note:** The file uses UTF-8 with BOM so Excel opens Chinese characters properly. If Chinese shows as gibberish in older Excel, open the CSV with Google Sheets instead (always UTF-8).

---

## 6. See and manage all sign-ups 查看所有當值紀錄

Admin tab → **"All sign-ups"** card.

- **Show:** dropdown lets you filter Upcoming only vs All sign-ups.
- Each row shows: date, time, volunteer, phone, and a **Delete** button.
- Click **Delete** to remove any shift (cancellations, duplicates, no-shows, etc.).

> ⚠️ **Reminder:** Deletes are permanent — there's no undo. Double-check before clicking.

---

## 7. Promote or demote an admin 升任/移除管理員

Admin tab → **"All volunteers"** card → in the **Admin** column, tick or untick the checkbox beside their name.

- ✓ Tick → they become admin immediately with the same powers as you.
- ☐ Untick → demoted back to regular volunteer.

> ⚠️ **Reminder — anti-lockout safety:** You cannot un-admin yourself. The checkbox beside your own name is disabled. To step down, promote someone else first, then ask them to demote you.

> ⚠️ **Reminder — same authority:** There are no admin tiers. Any admin you promote can see all data, delete anyone's sign-ups, and demote any other admin (including you). Only promote people you fully trust.

---

## 8. Common tasks & scenarios

### A volunteer can't sign in

Direct them to the **"Forgot password?"** link on the sign-in screen. Firebase emails the reset link.

If they never registered at all → have them use **"Register here"** OR create their account for them (Section 2).

### A volunteer wants to delete their account

Firebase Auth deletions must be done from the Firebase Console (for safety):

1. Firebase Console → **Authentication → Users** → find them → three-dot menu → **Delete account**.
2. Firestore Console → **Data → profiles** → delete their profile document.
3. Optionally delete their past sign-ups in **Data → signups**.

> ⚠️ **Reminder:** Once deleted, their history is gone. If you only want to pause a volunteer, don't delete them — just leave their account alone, or have them remove their upcoming sign-ups.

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

## 9. Become an admin (first-time setup)

You need to do this once when the app is first deployed:

1. Register as a regular volunteer at the app URL (fill in the full form), **OR** sign in with the Firebase-console-created account.
2. Go to Firebase Console → **Firestore Database → Data → profiles**.
3. Click your document (your userId).
4. Find the field `isAdmin` → click the pencil to edit.
5. Change the value from `false` to `true`.
6. Save (**Update**).
7. Reload the app in your browser. The **Admin** tab appears.

After that, you can promote others from the app itself — no console needed.

---

## 10. Troubleshooting

**Admin tab not showing** → your `isAdmin` isn't `true` in Firestore. Check the field, or ask another admin to toggle you on from the Admin tab.

**CSV opens with garbled Chinese in Excel** → Excel didn't detect UTF-8. The file includes a BOM so modern Excel should handle it. If it doesn't, open the CSV with Google Sheets instead (always UTF-8) or import into Excel via Data → From Text → pick UTF-8.

**"Could not update" when flipping admin toggle** → usually a Firestore rules issue. Check that `firestore.rules` is published in Firebase Console → Firestore → Rules. The current rules only let existing admins change other profiles.

**"Email already in use" when adding volunteer manually** → that email has an account already. Either use a different email, or in Firebase Console → Authentication → Users → delete the existing account first.

**App stuck on "Loading…"** → hard refresh the page (Ctrl+Shift+R on Windows/Chromebook, Cmd+Shift+R on Mac). If still broken, check the browser console (F12 → Console tab) for red errors.

**"Setup needed" yellow banner on live site** → the `firebaseConfig` in `index.html` is still the placeholder. Edit the file in GitHub, paste in your real Firebase config, commit.

**Login fails with "unauthorized domain"** → your GitHub Pages URL isn't in Firebase's authorized domains list. Firebase Console → Authentication → Settings → Authorized domains → add `engcorner147-hue.github.io`.

---

## Data Privacy & Security — your responsibilities as admin

Volunteers trust you with their personal data (phone, email, HKID prefix, emergency contact). Treat it accordingly.

- ⚠️ **Don't share CSV exports widely.** Keep them for AITECE coordination use only. Delete old exports from your devices.
- ⚠️ **Don't share screenshots of volunteer details** in public chats or on social media.
- ⚠️ **Secure your admin account.** Use a strong, unique password. Turn on 2FA on the Google account tied to Firebase.
- ⚠️ **Delete data on request.** If a volunteer asks to be removed, do it promptly (Section 8 → "A volunteer wants to delete their account"). PDPO gives them this right.
- 📝 **Data is stored in Google Firebase, Hong Kong region (asia-east2).** This stays within HK data jurisdiction.
- 📝 **The Privacy Notice** on the registration form tells volunteers what you'll do with their data. Don't use their data for anything outside what the notice promises (e.g. don't send marketing to their email, don't share phone lists with third parties).
- 📝 **Password handling.** When you create accounts from paper forms, share the initial password privately (direct WhatsApp, not group chat). Remind the volunteer to change it.
- 📝 **Only promote trusted people to admin.** Admins see everything. Review the admin list every so often.

If AITECE ever faces a data incident (leaked spreadsheet, lost device with admin access), act fast:
1. Change the Firebase admin password and Google account password.
2. Audit the admin list in the app and remove anyone you don't recognize.
3. Notify affected volunteers.
4. For a serious breach, HK PDPO expects notification to the PCPD (Privacy Commissioner for Personal Data).

---

## Reminders at a glance

- ⚠️ No admin tiers — promote with care. A new admin can demote you.
- ⚠️ You cannot un-admin yourself. Always keep at least one admin who isn't you, in case you lose access to your account.
- ⚠️ Deletes (shifts, accounts) are permanent. No undo.
- ⚠️ Changing initial password is on the volunteer — remind them.
- ⚠️ Paper-form email must be unique in Firebase.
- ⚠️ Paper form must be **signed** before admin creates the account from it.
- ⚠️ Don't share volunteer data outside AITECE coordination.
- 📝 CSV export is your backup — do one before big changes.
- 📝 Shift hours and sign-up window are editable in `index.html`.
- 📝 Data stays in Hong Kong (Firebase asia-east2 region).

---

*AITECE 147 English Corner · 九龍廟街 147 號*
