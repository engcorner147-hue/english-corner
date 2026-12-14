# Setup Guide

One-time setup for the AITECE 147 English Corner Volunteer Sign-up app.  
About 20 minutes total, all in a web browser. No terminal, no Node.js.

---

## Part A — Accounts

If AITECE already has a shared Google / GitHub account, use those. Otherwise create them:

1. **Google account** at [accounts.google.com](https://accounts.google.com). Example: `aitece147.volunteers@gmail.com`. Save the password somewhere the org can find it later.
2. **GitHub account** at [github.com](https://github.com) using the same email.
3. Turn on 2-factor authentication (2FA) on both — Settings → Security on each.

---

## Part B — Firebase project (~5 min)

4. Sign in to [console.firebase.google.com](https://console.firebase.google.com) with the AITECE Google account.
5. **Add project** → name it `english-corner` → skip Google Analytics → **Create project**.
6. Left sidebar → **Authentication** → **Get started** → **Email/Password** → enable the first toggle only → **Save**.
7. Left sidebar → **Firestore Database** → **Create database** → region `asia-east2 (Hong Kong)` → **Production mode** → **Create**.
8. **Rules** tab → delete everything → paste the contents of `firestore.rules` → **Publish**.
9. Gear icon (top-left) → **Project settings** → scroll to **Your apps** → click **</>** → nickname "English Corner" → **Register app**. Copy the `firebaseConfig = { ... }` block it shows you.
10. Open `index.html` in a text editor. Find the block near the top of the `<script>`:
    ```js
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      ...
    };
    ```
    Replace the whole object with the one you just copied. Save.

---

## Part C — Host on GitHub Pages (~5 min)

11. Sign in to [github.com](https://github.com) as the AITECE account → **+** (top-right) → **New repository**.
12. Name: `english-corner`. **Public**. Leave the rest alone. **Create repository**.
13. On the empty repo page, click the link **"uploading an existing file"**. Drag in all four files: `index.html`, `firestore.rules`, `README.md`, `USER_MANUAL.md`. Scroll down → **Commit changes**.
14. In the repo, **Settings** (top row) → **Pages** (left sidebar).
15. **Source:** Deploy from a branch. **Branch:** `main`, folder: `/ (root)` → **Save**.
16. Wait ~1 minute, refresh. The page shows a URL like `https://tovilam.github.io/english-corner/`. That's your live app.

---

## Part D — Connect Firebase to that URL (~2 min)

17. Firebase Console → **Authentication** → **Settings** tab → **Authorized domains** section → **Add domain**.
18. Paste the host part of your URL — e.g. `tovilam.github.io` (no `https://`, no path). Click **Add**.

Without this step, login will fail with an "unauthorized domain" error.

---

## Part E — Make yourself admin (~2 min)

19. Open your live URL. Click **Register here**. Fill the form with your own details. Submit.
20. Firebase Console → **Firestore Database → Data** tab → open `profiles` → click your document.
21. Find the field `isAdmin` → change `false` to `true` → **Update**.
22. Reload your live URL. The **Admin** tab now appears for you. Done.

From now on, you can promote or demote other admins from the Admin tab directly, no console needed.

---

## Updating the app later

To push a change: edit `index.html` in the GitHub web UI (pencil icon on the file) → **Commit changes**. The live site redeploys in under a minute.

## Notes

- **Costs:** Both Firebase Spark plan and GitHub Pages are free for this scale. No credit card needed.
- **Forgot admin password?** Use **Forgot password?** on the sign-in screen — Firebase emails a reset link.
- **Sign-up window:** Volunteers can sign up for shifts within 5 weeks of today. Change `MAX_WEEKS_AHEAD` in `index.html` to adjust.
- **Hours:** 11 AM to 6 PM. Change the `HOURS` constant in `index.html` to adjust.
