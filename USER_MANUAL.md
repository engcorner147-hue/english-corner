# User Manual

For volunteers and admins of the AITECE 147 English Corner Volunteer Sign-up app.

---

## For volunteers 義工

### Register (first time)

1. Open the app URL.
2. Click **Register here**.
3. Fill in the full form (5 sections):
   - **Personal Info** — name, Chinese name, phone, email, HKID first 4 digits (optional).
   - **Language Skills** — pick your level for English, Cantonese, Mandarin, other.
   - **Skills & Services** — tick what you can help with.
   - **Availability** — preferred days and time slots.
   - **Emergency Contact & Declaration** — name, phone, relationship, signature.
4. At the bottom, set a password (at least 6 characters).
5. Click **Create account & submit registration**.

You're now signed in.

### Sign in (later visits)

1. Open the app URL.
2. Enter your email and password → **Sign in**.

### Sign up for a shift

1. Make sure you're on the **Shift sign-up** tab.
2. Pick a date (month + day) and time (start + end). Sign-ups are open up to 5 weeks ahead.
3. Click **Sign up**.
4. The shift appears in **Your sign-ups** below.

### Remove one of your sign-ups

In **Your sign-ups**, click **Remove** next to the shift you want to cancel.

### See who else is covering

Click the **Dashboard** tab. The grid shows every slot for the week, color-coded:

- Red: no volunteer yet
- Yellow: 1 volunteer
- Green: 2 volunteers
- Darker green: 3 or more

Below the grid, **Coverage by day** lists each day's volunteers with their time ranges.

Arrows let you move to other weeks (up to 5 weeks ahead).

### Edit your profile

1. Click the **My profile** tab.
2. Review your details.
3. Click **Edit profile** to change anything (name, phone, availability, emergency contact, etc.).
4. **Save changes**.

Note: your email can't be changed here (it's tied to your login). To change it, contact the admin.

### Forgot your password

1. On the sign-in screen, enter your email in the Email field.
2. Click **Forgot password?**.
3. Firebase emails you a reset link. Check your inbox (also check Junk/Spam).

### Sign out

Top-right corner of the header → **Sign out**.

---

## For admins 管理員

An admin sees everything a volunteer sees, plus an **Admin** tab with extra tools.

### Add a shift for someone else

Use this when a volunteer tells you by phone or in person that they can cover a shift.

1. **Admin** tab → **Add a shift for someone** card.
2. Pick the volunteer from the dropdown.
3. Pick date and time.
4. Click **Add shift**.

### Delete anyone's sign-up

1. **Admin** tab → **All sign-ups** card.
2. Use the **Show** dropdown to filter upcoming vs all.
3. Find the row → click **Delete**.

### View all volunteers

**Admin** tab → **All volunteers** card shows every registered volunteer with:

- Name (English + Chinese)
- Phone, email
- Languages, skills (short codes)
- Emergency contact
- Number of shifts they've signed up for
- Admin toggle

### Promote or demote an admin

1. **Admin** tab → **All volunteers** card.
2. Find the person → tick the **Admin** checkbox to promote, untick to demote.
3. The change takes effect immediately.

You can't un-admin yourself (prevents accidental lock-out). To step down, promote someone else first and ask them to demote you.

### A volunteer can't sign in / forgot password

Direct them to the **Forgot password?** link on the sign-in screen. Firebase handles the reset email.

If they never received the welcome email or the account was never created, have them use **Register here** with their details.

### A volunteer wants to delete their account

Firebase Auth deletions must be done from the Firebase Console (for safety — Firebase doesn't want random web code deleting accounts):

1. Firebase Console → **Authentication → Users** → find them → three dots → **Delete account**.
2. Firestore Console → **Data → profiles** → delete their profile doc.
3. Optionally, delete their past sign-ups in **Data → signups**.

### Changing the sign-up window or shift hours

Edit `index.html` in the GitHub repo:

- `MAX_WEEKS_AHEAD` — how many weeks ahead volunteers can sign up (currently 4, meaning this week + next 4 = 5 weeks).
- `HOURS` — the hour slots available (currently `[11,12,13,14,15,16,17]` = 11 AM to 6 PM).

Commit the change and GitHub Pages redeploys in about a minute.

---

## Troubleshooting

**"Loading…" forever** — usually the browser cached an old version. Hard refresh: Ctrl+Shift+R (Windows/Chromebook) or Cmd+Shift+R (Mac).

**"Unauthorized domain" error on sign-in** — the deploy URL isn't in Firebase's authorized domains list. See `SETUP.md` Part D.

**Can't see the Admin tab** — your `isAdmin` flag isn't `true` in Firestore. An existing admin can toggle it, or edit the field directly in Firebase Console.

**Can't sign up for a shift** — check the date is within the next 5 weeks. Dates outside the window won't appear in the day dropdown.

**Something else** — paste any red error from the browser console (press F12 → Console tab) and send to the maintainer.
