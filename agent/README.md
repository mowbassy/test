# Stillpoint journal

Stillpoint is a small, static journal for reflection alongside a Reiki practice. It uses Firebase Authentication for email/password accounts and Cloud Firestore for account-specific entries. Daily prompts are shuffled per account and stay consistent across devices. The 21-day sequence starts when an account first opens the journal; each day is a 24-hour period from that start time.

## Connect Firebase

1. Create a Firebase project and register a **Web app** in Project settings.
2. Copy the web app's `apiKey`, `authDomain`, `projectId`, and `appId` into `firebase-config.js`. This browser config is public; do not use a service-account key.
3. In **Authentication → Sign-in method**, enable **Email/Password**.
4. Create a **Cloud Firestore** database.
5. In **Firestore Database → Rules**, publish the contents of `firestore.rules`. These rules restrict profiles and entries to their signed-in owner.
6. In **Authentication → Settings → Authorized domains**, add `mowbassy.github.io` for the GitHub Pages site.
7. Publish the `agent` folder. The journal will be at `/test/agent/` for the `mowbassy.github.io/test` project site.

Entries are stored under `users/{userId}/entries`; the account's journey start time is stored at `users/{userId}`. Sign in with the same account on another device to sync entries.

## Before sharing

- Confirm the Firestore rules are published. The HTML and Firebase web config are public; the rules enforce data access.
- Create a test account, save an entry, sign out, then sign back in and verify the entry is still there.
- A user can only read, change, or delete entries in their own account. Password reset is handled by Firebase Authentication.
