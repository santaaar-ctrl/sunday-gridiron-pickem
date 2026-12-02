# Family NFL Pick'em — starter website

This is a mobile-friendly website starter using Firebase Authentication (Google sign-in) and Cloud Firestore.

## Included
- Football-field-inspired green turf theme, yard-line background, and condensed scoreboard-style typography
- Google sign-in
- One submission per Google account per week
- Unique confidence values (1 through the number of games)
- Private picks: members can read only their own submissions; the administrator can read all
- My Picks & Results history
- Season leaderboard
- Admin area to enter schedules and game winners

## Before it can go live
You need a Firebase project. The app is not connected to an account yet, and it is not published.

1. On a computer, open https://console.firebase.google.com/ and create a project.
2. In Project settings, add a Web app and copy its Firebase config.
3. In Authentication > Sign-in method, enable Google.
4. In Firestore Database, create a database.
5. Replace the placeholder values in `index.html` in `firebaseConfig`.
6. Replace `REPLACE_WITH_YOUR_GOOGLE_EMAIL` in BOTH `index.html` and `firestore.rules` with the Google email you will use as administrator.
7. Publish the rules from `firestore.rules` in Firestore > Rules.
8. For hosting, install Node.js and Firebase CLI on a computer, then run:
   - `npm install -g firebase-tools`
   - `firebase login`
   - `firebase init hosting` (choose this folder, public directory `.`, configure as single-page app: No)
   - `firebase deploy`

## Important notes
- Add the deployed website domain to Firebase Authentication > Settings > Authorized domains if it is not added automatically.
- Create each week's schedule in the Admin tab after signing in as the administrator.
- This starter does not automatically import the NFL schedule or official team helmet images yet. The first version uses team names; those can be added once the core sign-in and scoring flow is working.
- This is a starter implementation, not a fully audited production service. Before inviting the whole family, test with a second Google account and confirm that account cannot see another person's picks.
- Google sign-in may be restricted for managed school/work accounts. Personal Google accounts are preferable.
