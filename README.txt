THE EVERYDAY SUTRA — VERSION 1.0

CONTENTS
- index.html: the app
- manifest.webmanifest: installable PWA settings
- sw.js: basic offline caching
- icon.svg: app icon

PREVIEW
Open index.html in a browser. For installability and offline caching, deploy over HTTPS.

FREE LAUNCH USING CLOUDFLARE PAGES
1. Create a free GitHub account at https://github.com/
2. Create a new public repository named everyday-sutra.
3. Upload all four files from this folder to the repository root.
4. Create a free Cloudflare account at https://dash.cloudflare.com/
5. In Cloudflare, open Workers & Pages > Create > Pages > Connect to Git.
6. Select the everyday-sutra repository.
7. Framework preset: None. Build command: leave blank. Build output directory: /
8. Deploy. Cloudflare will provide a *.pages.dev URL.
9. Open the URL on Android or iPhone.
   - Android: browser menu > Install app / Add to Home screen.
   - iPhone Safari: Share > Add to Home Screen.

IMPORTANT
- This is a first MVP, not a native App Store / Google Play app.
- The journal is saved only in the browser's local storage on that device. It is not synced or backed up.
- The contact email is a placeholder. Replace hello@theeverydaysutra.com before public launch.
- Events are illustrative planned offerings, not real bookable events.
- Free hosting and platform terms can change. A custom domain is optional and usually costs money.
- Before collecting user accounts, payments, health details or community posts, add appropriate privacy, security and moderation features.
