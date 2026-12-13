# Ky Mon Don Giap PWA

Web app based on the supplied Vietnamese HTML. The traditional calculations and scoring are retained, not independently verified. Solar time correction is longitude-only.

## Deploy
- Create a new GitHub repository `ky-mon-don-giap` (private recommended).
- Upload the files in this folder, including source.html, build.mjs, package.json and vercel.json. The dist directory is optional.
- Import the repository in Vercel. Framework: Other; build command: npm run build; output directory: dist.
- No environment variables are needed. Subsequent main-branch commits trigger deployment if linked to Vercel.
- Local: npm install && npm run build; serve dist with a static HTTP server.

The app saves charts and longitude on this device only. Offline use is supported after the service worker successfully caches assets. Android install depends on the browser; on iOS use Safari Share > Add to Home Screen.
