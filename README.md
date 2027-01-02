# Tutorbook-app
## Online account and relief sharing (optional)

Tutorbook works fully on the phone without an account. To back up data online, use more than one device, and share relief lessons between tutors, set up a free Firebase project once:

1. Go to console.firebase.google.com and create a project (Google Analytics not needed).
2. Build → Authentication → Get started → Sign-in method → enable **Google**. Under Settings → Authorised domains, add `siazeee.github.io`.
3. Build → Firestore Database → Create database → region `asia-southeast1` (Singapore) → production mode.
4. Firestore → Rules: paste the contents of `firestore.rules` from this repo and Publish.
5. Project settings → General → Your apps → add a Web app (</>) → copy the `firebaseConfig`.
6. In Tutorbook: Settings → Tutorbook account → Setup: Firebase project → paste the config → Save config → Sign in with Google.

Each tutor in the group pastes the same config and signs in with their own Google account. To send a relief lesson, add the co-tutor's Tutorbook email in Reschedule → Relief by co-tutor.

## Invite-only access (access codes)

When `TB.inviteOnly` is `true` (top of the script in `index.html`) and `TB.firebase` holds the Firebase config, Tutorbook opens on a locked screen: testers sign in with Google and enter an access code. The Firestore rules refuse to store or send data for anyone without a valid code.

To make yourself admin: sign in once, copy your Account ID from Settings → Tutorbook account, then in Firebase console → Firestore → Start collection `admins` → Document ID = your Account ID (add any field, e.g. `name: "Nyx"`). Reopen Tutorbook and the Admin: access codes section appears in Settings.
