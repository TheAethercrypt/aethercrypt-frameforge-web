# FrameForge Web v0.2 — The Aethercrypt

## Run
Extract the ZIP and open `index.html` in Chrome or Edge. No build tools required for the local beta.

## Added in v0.2
- A project-library home screen before opening the editor.
- Create projects; default name is **Proyecto nuevo**.
- Project cards show last-updated date and have a three-dot menu: rename, duplicate, delete.
- Custom Aethercrypt favicon.
- Resizable media and inspector panels on desktop (drag the narrow divider).
- Aethercrypt-styled range sliders.
- Export dialog with MP4/WebM choice and 720p, 1080p, 1440p, 4K resolutions plus 24/30/60 fps.
- Browser-based visual timeline rendering. MP4 works only where the browser exposes a compatible H.264 MediaRecorder encoder; otherwise choose WebM or use a browser with MP4 recording support.

## Important limitations — read before relying on these features
### MP4 export
The export engine is an early browser-renderer. It renders visual clips and transforms. Audio mixing, transitions, effects, and full professional compositing are not included. High resolutions can use substantial memory. Browser codec support varies; the app checks for native MP4 recording support and will tell you if it is unavailable. It does not silently rename a WebM file to MP4.

### CapCut / Alight Motion / Keyflow imports
Direct imports are **not implemented**. These applications use different project structures, and some formats are proprietary or package media in app-specific ways. A reliable importer needs real sample project files and format research. The planned safe route is to begin with interchange formats such as XML/EDL where available, then build separate adapters for each app. Do not assume changing a file extension will convert a project.

### Google account and cross-device sync
The sign-in button is a placeholder. Real Google login and mobile/Desktop synchronization require a Firebase project (or equivalent backend), OAuth configuration, database rules, and media storage. Do not put private service-account keys in frontend code. For Firebase, create a project, enable Google Authentication, configure Firestore and Storage, then implement secure per-user rules. This ZIP deliberately does not pretend localStorage is cloud sync.

### Local project storage
Project metadata and timeline structure are saved in this browser's localStorage. Imported media is not embedded and object URLs are session-only. Re-import media after a reload. Cloud media upload is part of the future sync milestone.

## Files
- `index.html` — dashboard, editor and dialogs
- `styles.css` — Aethercrypt design system, responsive layout and resize handles
- `app.js` — project dashboard, timeline, preview, export prototype and local persistence
- `favicon.svg` — Aethercrypt FrameForge icon

## Next milestones
1. Firebase Authentication + Firestore project metadata + Cloud Storage media sync.
2. Robust render pipeline with audio mixing and MP4 fallback encoding (e.g. FFmpeg/WASM or a desktop/native render service).
3. Interchange import adapters, starting from sample XML/EDL projects.
4. App-specific importers only after validating actual CapCut, Alight Motion and Keyflow export formats.
5. Desktop/mobile packaging with the same account-backed project library.
