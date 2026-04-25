# Largo Financial Group — Static Website

This is a static export of the Largo Financial Group website, ready for Firebase Hosting deployment.

## Contents

- `index.html` — Main landing page
- `404.html` — Custom 404 error page
- `_next/` — Next.js static assets (JS, CSS chunks)
- `deals/` — Transaction thumbnail images (20 deal logos)
- `avatar.png` — Bradley D. Zinn headshot
- `bob-zinn.jpg` — Robert G. Zinn headshot
- `logo.png` — Largo Financial Group logo
- `firebase.json` — Firebase Hosting configuration

## Sections

1. **Hero** — M&A Advisory headline with trust badges
2. **Services** — SBA, Pari Passu, C&I loan cards
3. **About** — Robert G. Zinn & Bradley D. Zinn team profiles
4. **Recent Transactions** — 20 closed deal tombstones with images
5. **Contact** — Email links to bdzinn@largofinancial.net

## Deploy to Firebase Hosting

### Prerequisites
1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Have a Firebase project created at https://console.firebase.google.com/

### Option A: New Firebase Project
```bash
cd dist/
firebase init hosting
# Select your project, set public dir to current (.)
firebase deploy
```

### Option B: Existing Firebase Project
```bash
cd dist/
firebase use YOUR_PROJECT_ID
firebase deploy --only hosting
```

### Option C: Via GitHub Actions (CI/CD)
1. Push the `dist/` folder contents to a GitHub repository
2. In Firebase Console → Hosting → Connect custom domain or GitHub
3. Follow the GitHub Actions setup wizard

## Custom Domain

After deployment, go to Firebase Console → Hosting → Add custom domain
Follow the instructions to point your domain's DNS records to Firebase.

## Notes

- This is a **static export** — no server-side rendering or API routes
- All images are included in the bundle
- The site is fully responsive (mobile, tablet, desktop)
- Cache headers are configured for optimal performance
