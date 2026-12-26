# Shopping List — Project Handover

**Repo:** https://github.com/derickdss/ShoppingApp (public)
**Firebase project:** `derickdssshoppingapp`
**Handover date:** 2026-12-26
**Status:** Feature-complete for MVP. Cloud-function email is wired but the final deploy step (adding `RESEND_API_KEY`) was in progress.

---

## 1. What this app is

A shared shopping-list app for a household. One person creates a "household",
others join (by code or by email invite), and everyone in the household sees the
same lists in real time on their own phones. Built in the same style as the
"Child Genius" kids-games app (React Native + Expo, colorful card UI).

**Core loop:**
1. Sign in with Google.
2. Create a household (or join one with a 6-char code / accept an email invite).
3. Create shopping lists. Each list opens as a single vertical page of
   collapsible accordions — one per supermarket section.
4. Add / tick-off / delete items. Add your own sections.
5. Every member's phone updates live (Firestore `onSnapshot`).

---

## 2. Tech stack

| Layer | Tech |
|---|---|
| App | React Native 0.86 / Expo SDK 57 / React 19 |
| Navigation | React Navigation (native-stack), 2 screens: Home, ListEditor |
| Local storage | `@react-native-async-storage/async-storage` (offline-first) |
| Backend | Firebase: Auth (Google), Firestore, Cloud Functions (v2, Node 20) |
| Email | Resend (via Cloud Function) |
| Mobile build | EAS Build / EAS Submit (Android app-bundle for Play Store) |

---

## 3. File map

```
App.js                      Root: nav container + ListsContext provider
app.json                    Expo config (Android package = com.shopping.list  <-- see Open Items)
eas.json                    EAS build/submit profiles (dev/preview/production)
firebase.json               Firebase config (functions block; NO secrets committed)
.firebaserc                 Pins CLI to project "derickdssshoppingapp"
babel.config.js             Babel preset

components/
  Home.jsx                  Sign-in bar, create/join household, list of existing lists,
                            invite prompt, opens HouseholdPanel
  ListEditor.jsx            The accordion page for one list; add section, rename, delete
  Accordion.jsx             One collapsible section; add/tick/delete items
  HouseholdPanel.jsx        Member management: roles, access windows, add by email, share code
  PromptModal.jsx           Reusable modal (replaces Alert.alert, which is a no-op on web)

utils/
  firebase.js               Firebase init, Google sign-in (redirect flow), per-user list sync,
                            user-profile email store + findUserByEmail. Firebase web config lives HERE.
  household.js              Household CRUD, roles, invitations, live subscriptions (the backend logic)
  useHousehold.js           Hook: tracks auth + current household + pending invite
  useLists.js               Hook: single source of truth for the list collection (local + cloud + shared)
  ListsContext.js           React context exposing lists state to screens
  sections.js               DEFAULT_SECTIONS (the 8 supermarket accordions) + buildNewList/formatDate
  storage.js                AsyncStorage load/save of the whole list collection

functions/
  index.js                  Cloud Function "invitationEmail": on write to invitations/{email},
                            sends the invite email via Resend
  package.json              firebase-admin, firebase-functions v5, resend v4

styles/App.styles.js        COLORS + shared styles
README.md                   User-facing run instructions (needs refresh — see Open Items)
```

---

## 4. Data model (Firestore)

```
users/{uid}                          { email }                      # enables "add member by email" lookup
users/{uid}/data/lists               { lists: [...], updatedAt }    # private per-user mirror (when not in a household)

households/{CODE}                    { name, code, members: [...], createdAt }
households/{CODE}/lists/data         { lists: [...], updatedAt }    # the SHARED list collection (live)

invitations/{email}                  { email, householdCode, householdName,
                                       invitedBy, createdAt, status }  # pending invite; triggers the email function
```

**Member shape:** `{ uid, email, joinedAt, role, expiresAt }`
- `role`: `creator` | `admin` | `member`
- `expiresAt`: timestamp or `null` (= forever). Creator is always active.

**Roles & rules (enforced in `utils/household.js`):**
- **creator** — full control, can never be removed or have access changed by others.
- **admin** — add/remove members, set access windows, toggle admins, control per-list sharing.
- **member** — reads/writes the lists they can access.
- A household must always keep at least one admin (creator counts).

**Per-list sharing:** each list may carry `sharedWith: [uid,...]`. Empty/absent =
whole household; non-empty = only those members (+ creator) see it.

---

## 5. Features (current)

- Create new shopping list; existing lists shown with title + date.
- Default title = creation date/time, e.g. "17 Oct 2026, 3:05 PM-list".
- 8 default accordion sections (Fruits & Veggies, Butter & Cheese, Dairy, Bread,
  Tea/Coffee & Cereals, Soaps/Shampoo/Toothpaste, Laundry & Dishwash, Frozen).
- Add custom sections. Add / tick-off / delete items.
- Google sign-in (redirect flow — works on web AND phones).
- Household create / join-by-code / leave.
- Add member by email: instant add if they've signed in before, otherwise a
  pending invitation + email.
- Email invitation via Resend Cloud Function.
- Real-time sync across all household members' devices.
- Offline-first: always writes to AsyncStorage; syncs when online/signed-in.

---

## 6. Secrets & environment variables  ⚠️ IMPORTANT

The repo is **public**, so no secret is ever committed. Current approach:

- **`RESEND_API_KEY`** — lives ONLY in the local `firebase.json` on the deploy
  machine, under `functions.environmentVariables`. It is NOT in git.
- **`FROM_EMAIL`** (optional) — same place; defaults to Resend's test sender.

**On the deploy machine, `firebase.json` should read:**
```json
{
  "functions": {
    "source": "functions",
    "runtime": "nodejs20",
    "ignore": ["node_modules", ".git", "*.js.map"],
    "environmentVariables": {
      "RESEND_API_KEY": "re_...your key..."
    }
  }
}
```

**To stop git from ever committing that local edit:**
```bash
git update-index --skip-worktree firebase.json
```
(Reverse with `--no-skip-worktree` if you ever need to change the committed version.)

**Why not `firebase functions:secrets:set`?** The project is on the **Spark
(free) plan**, which has no Cloud Secret Manager. That's why the key goes through
`firebase.json` env vars instead. (Upgrading to Blaze would re-enable
`secrets:set`, but is not required.)

**The Resend key value is NOT stored in this repo** (it's public). It lives in the
local `firebase.json` on the deploy machine — see the snippet above. Rotate it at
https://resend.com/api-keys if it ever leaks.

---

## 7. Setup & run (local)

```bash
git clone https://github.com/derickdss/ShoppingApp.git
cd ShoppingApp
npm install
npx expo start          # scan QR with Expo Go, or press a / i
```

Google sign-in needs a **native build** (Expo Go can't open Google's popup):
```bash
npx expo run:android    # or run:ios, or an EAS dev build
```

---

## 8. Firebase setup (already done for this project)

1. Project `derickdssshoppingapp` created; web config pasted into `utils/firebase.js`.
2. **Auth → Sign-in method → Google** enabled.
3. **Firestore** created.
4. **Cloud Functions** source in `functions/`, runtime node20.

**Firestore rules** (reference — keep owner/household access):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow get: if request.auth != null;
      allow create, update: if request.auth != null && request.auth.uid == uid;
      match /{sub=**} { allow read, write: if request.auth != null && request.auth.uid == uid; }
    }
    match /households/{code} {
      allow read, write: if request.auth != null;   // membership enforced in app
      match /{sub=**} { allow read, write: if request.auth != null; }
    }
    match /invitations/{email} {
      allow read, write: if request.auth != null;
    }
  }
}
```
> Note: household/invitation rules are open to any signed-in user; membership
> checks are enforced in app code. Tighten if the threat model requires it.

---

## 9. Deploying

**Cloud Function (email):**
```bash
# one-time, on the deploy machine: add RESEND_API_KEY to firebase.json (see §6)
git update-index --skip-worktree firebase.json
npm install -g firebase-tools        # or use npx firebase-tools
npx firebase deploy --only functions
```

**Android app (EAS):**
```bash
npm install -g eas-cli
eas login
eas build --platform android --profile production   # app-bundle for Play Store
eas submit --platform android --profile production  # internal track
```

---

## 10. Known decisions & gotchas (read before changing code)

- **`signInWithRedirect`, not popup** — Google's popup can't open on a phone;
  redirect works on web + native. Don't "fix" this back to popup.
- **`Modal` instead of `Alert.alert`** — `Alert` is a silent no-op on web, so all
  confirmations (e.g. delete) use `PromptModal`.
- **Delete bin button** — had to be un-nested from the list row and given a bigger
  hit target; it was unresponsive before. Keep the touchable outside the row press area.
- **Whole-collection sync** — lists are stored as ONE document per household/user,
  not per-list docs. Simple, but a large household collection means bigger writes.
  Fine at current scale; revisit if collections get huge.
- **Spark plan** — no Secret Manager, no always-on billing. See §6.
- **Invite email has no link** — it deliberately says "open the app and sign in",
  because a deep link wasn't set up. (See Next Steps.)

---

## 11. Open items / next steps

1. **Android package ID** — `app.json` currently sets `com.shopping.list`. The
   requested ID was `com.derickdssShoppinglist`. Decide and set it BEFORE the first
   Play Store upload (the package name is permanent once published).
   ```json
   "android": { "package": "com.derickdssShoppinglist", "versionCode": 1 }
   ```
2. **Finish the function deploy** — add `RESEND_API_KEY` to local `firebase.json`
   (§6) and run `npx firebase deploy --only functions`, then send a test invite.
3. **GitHub PAT has EXPIRED** (confirmed 401 "Bad credentials" on 2026-12-26). The
   token embedded in the git remote URL (`.git/config`) was created ~mid-Oct and has
   hit its expiry. **Any push/pull will fail until you generate a new one:**
   - Go to https://github.com/settings/tokens → *Fine-grained tokens* → Generate new.
   - Repository access: **Only select repositories → ShoppingApp**.
   - Permissions: **Contents → Read and write**.
   - Set a long expiry (or none), then update the remote:
     `git remote set-url origin https://x-access-token:<NEW_TOKEN>@github.com/derickdss/ShoppingApp.git`
   - Note: the old token was also pasted into the build chat, so rotating it is good
     hygiene regardless. Longer term, switch the remote to SSH to avoid tokens in URLs.
4. **README is stale** — it still describes the old per-user sync model and doesn't
   mention households, invitations, or the email function. Refresh it.
5. **Deep link for invites** (optional) — add an Expo deep-link scheme so the invite
   email can contain a "Join household" button instead of "open the app manually".
6. **Tighten Firestore rules** for `households` / `invitations` if needed (§8).
7. **No automated tests** — none exist. At minimum, add a smoke test for
   `buildNewList` and the role rules in `household.js`.

---

## 12. Quick reference

| Thing | Where |
|---|---|
| Firebase web config | `utils/firebase.js` |
| Household / invite logic | `utils/household.js` |
| Default sections | `utils/sections.js` |
| Email function | `functions/index.js` |
| RESEND_API_KEY | local `firebase.json` (not in git) |
| Android package | `app.json` → `expo.android.package` |
| Build profiles | `eas.json` |
| Firestore project | `.firebaserc` → `derickdssshoppingapp` |
