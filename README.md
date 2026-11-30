# UltraVideo AI — web and iPhone starter

Responsive prototype for previewing images/videos. **It is not yet a real AI processing or video transcoding service.**

## Current capabilities
- Upload and preview local image/video files in the browser.
- Demo image filters and PNG export.
- Responsive interface suitable for mobile Safari.
- PWA manifest and service-worker scaffolding.
- Capacitor configuration for a native iOS wrapper.
- GitHub Actions workflow to deploy to GitHub Pages automatically on pushes to `main`.

## Deploy on GitHub Pages
1. Upload the contents of this folder to the root of `MEM4UK42/ultravideo-ai` on the `main` branch.
2. Open **Settings → Pages**. If prompted, choose **GitHub Actions** as the source.
3. The included `.github/workflows/pages.yml` deploys on each push to `main` and can also be started manually under **Actions**.
4. The Pages URL will be shown in **Settings → Pages** after the workflow succeeds. For this repository it is expected to be `https://mem4uk42.github.io/ultravideo-ai/`, but verify it in Pages settings.

## Add to iPhone Home Screen
Once the HTTPS Pages site is published, open it in Safari on iPhone → Share → Add to Home Screen → Add.

## Native iOS wrapper (Mac required)
Install Node.js, then from this project folder run:
```bash
npm install
npx cap add ios
npx cap sync ios
npx cap open ios
```
Use Xcode to build and sign. Apple signing credentials and a Mac/Xcode are needed for a distributable native app. The iOS folder is generated locally and intentionally not committed.

## Limitations / next work
- Real AI upscaling requires an inference model and backend.
- Video export to MP4/MOV with resolution/FPS settings requires server-side processing (for example FFmpeg); UI controls currently do not transcode.
- No file upload backend/database is connected yet.
