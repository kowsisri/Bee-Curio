# Bee-Curio / Doctoral HQ

## Firebase cloud sync setup

This build keeps the existing dashboard and adds Google sign-in with Firebase Authentication plus per-user Firestore sync.

1. In Firebase Console, open **Firestore Database → Rules**.
2. Replace the current rules with the contents of `firestore.rules`, then click **Publish**.
3. In **Authentication → Settings → Authorized domains**, make sure `kowsisri.github.io` is listed. Add it if missing.
4. Upload the contents of this folder to the existing `Bee-Curio` GitHub repository, replacing the old `index.html` and adding `firestore.rules` (the rules file is for the Firebase Console; GitHub does not publish it as database rules automatically).
5. Open `https://kowsisri.github.io/Bee-Curio/` and click **Sign in**. Use the same Google account on your laptop and phone.

## Data notes

Tasks, research records, milestones, habits, events, and dashboard settings sync to the signed-in user's Firestore document at `users/{uid}`. Photo uploads remain local to each browser/device to avoid exceeding Firestore's document size limit. Keep using **Export JSON** for an independent backup.

The Firebase web config in `index.html` is a client configuration, not a service-account secret. Security is enforced by Authentication and the Firestore rules above. Never publish service-account private keys.
