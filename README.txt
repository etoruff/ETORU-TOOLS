ETORU TOOLS — GITHUB PACKAGE

Files:
- index.html: public website. No admin link or admin controls are shown to visitors.
- admin.html: separate admin portal at /admin.html
- firebase-config.js: paste your Firebase Web App config here.
- firestore.rules: starter Firestore rules.

IMPORTANT STATUS:
This package separates the public page and admin page, but it is NOT yet a live shared marketplace.
The current index.html store still uses browser-local IndexedDB for listing posts. It does not yet submit/read listings through Firestore, and the existing image uploader is local-only.
admin.html expects Firestore collection "listings" and documents with status "pending" or "approved".
Before admin login works:
1. Fill firebase-config.js with the Web App config.
2. Enable Email/Password Authentication.
3. Set the admin custom claim (admin=true) for your UID using a trusted Firebase Admin SDK environment.
4. Publish firestore.rules in Firebase Console.
5. Do not put service-account private keys in GitHub.
6. Firebase Storage currently requires billing in this project; use a separate image host or enable billing only after reviewing costs.

GitHub Pages:
Upload these files to the repository root. Public site: /index.html
Admin URL: /admin.html (share only with yourself; actual protection is Firebase auth + custom claim, not URL secrecy).
