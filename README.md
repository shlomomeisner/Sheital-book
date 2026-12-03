# Sheitel Book

Client, wig, payment, repair and appointment tracker for a sheitel (wig) business.
Plain HTML, hosted free on GitHub Pages, data in Firebase (free tier).

## One-time setup (~10 minutes)

1. **Firebase project** — go to console.firebase.google.com → Add project (Analytics off).
2. **Login** — Build → Authentication → Get started → enable **Email/Password**.
   Then Users → **Add user** for your mom (her email + a password) and for yourself.
   Nobody else can sign up; only users you add exist.
3. **Database** — Build → Firestore Database → Create database (production mode).
   Rules tab → paste `firestore.rules`, put both emails in, Publish.
4. **Web config** — Project settings → Your apps → Web (`</>`) → register.
   Copy `apiKey`, `authDomain`, `projectId`, `appId` into `config.js`.
5. **Allow the site** — Authentication → Settings → Authorized domains → add `YOURNAME.github.io`.
6. **GitHub Pages** — repo Settings → Pages → Deploy from branch `main`, folder `/`.
   The app is then at `https://YOURNAME.github.io/Sheital-book/`.
7. On her phone: open the link → Share → **Add to Home Screen**.

The Firebase config in `config.js` is not a secret; the rules in step 3 are what keep the data private.
