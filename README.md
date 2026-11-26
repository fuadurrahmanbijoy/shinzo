# Shinzo PWA — Glass Motion

## Deploy to GitHub Pages
1. Extract this ZIP.
2. Upload **all files and the `icons` folder** to the root of your `shinzo` repository (replace the old app files).
3. Commit the changes.
4. In GitHub, open **Settings → Pages** and ensure Pages is deploying from the intended branch and root folder.
5. Open the published HTTPS URL in Chrome on Android.
6. Use Chrome's menu → **Install app** or **Add to Home screen**.

## Offline behaviour
The service worker caches the application shell and icons on the first successful visit. After that, the app shell can reopen offline. The first visit must be online, and the site must be served over HTTPS (GitHub Pages does this) or localhost.

## Updating
When publishing a new build, change `CACHE_NAME` in `sw.js` (for example, `shinzo-shell-v2`). The browser installs the new cache and removes the previous Shinzo shell cache during activation.

## Important
- Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` together.
- Do not open `index.html` as a local file and expect PWA installation or service-worker offline support; serve it through HTTPS or localhost.
- This package preserves the existing embedded dataset and application code.
