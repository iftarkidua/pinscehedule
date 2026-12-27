# PinPulse Studio

Pinterest Bulk CSV Scheduler, **ArtKit B&W Converters**, and **WebDrop** — available as both an **Android APK/AAB** and a standalone **GitHub Pages Web App** (`index.html`).

---

## Live Web Tool Link (GitHub Pages)

Once GitHub Pages is enabled for this repository, open your live tool directly here:

- **URL format:** `https://<YOUR-GITHUB-USERNAME>.github.io/<YOUR-REPO-NAME>/`

> Replace `<YOUR-GITHUB-USERNAME>` and `<YOUR-REPO-NAME>` with your actual GitHub username and repository name after pushing. (Do **not** open `github.com/.../blob/main/index.html` — that shows source code preview instead of running the app.)

### How to Turn On GitHub Pages (1 Time Setup)
1. Push this repository to GitHub (both `index.html` and `.nojekyll` are already in the root folder).
2. Open your repo on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait ~1 minute and refresh the Pages settings screen — GitHub will display your clickable live URL.

---

## Included Files

| File | Purpose |
| --- | --- |
| `index.html` | Standalone laptop & mobile web edition (runs directly on GitHub Pages) |
| `.nojekyll` | Tells GitHub Pages to serve `index.html` directly without Jekyll processing |
| `pinpulse-blogger-theme.xml` | Valid Blogger XML theme edition (`Theme → Restore` or `Edit HTML`) |
| `app/src/PinPulse-debug.apk` | Installable Android debug APK |
| `app/src/PinPulse-debug.aab` | Android App Bundle |

---

## Key Features (Web & Android)

- **Pins Queue & Auto Pipeline:** Upload photos (auto WebP + active image host upload), paste direct image URLs, edit pins, and run **Analyze All**.
- **Pre-Analyze Controls:** Set Batch Name, Pinterest Board, custom **Title & Description Style**, and **Must-Include Keywords**.
- **Auto-Retry:** Failed pins automatically retry after 5 minutes (foreground service on Android; while tab stays open on web).
- **ArtKit B&W Converters:** Coloring Page B&W, Dot Trace B&W, Pixel Grid Converter, and Bulk B&W (up to 20 images).
- **Schedule & CSV Export:** Daily cadence plus **Post Only Once a Week** (1 pin/week per batch or across all batches), with Pinterest CSV preview & download.
- **Settings Hub:**
  - Language selector (English, Hinglish, Hindi, French, Spanish, German, Portuguese, Italian, Arabic, Japanese) + **Hinglish Naughty Mood**.
  - **WebDrop** WebP converter/uploader.
  - **Multi-Key API & Tokens Hub** with automatic fallback rotation for Gemini, ImgBB, Cloudinary, Freeimage.host, Imgur, Google Drive, and Firebase.
  - **4-digit PIN App Lock** (salted SHA-256 hash stored locally; supports keyboard entry `0–9`, `Backspace`, `C`/`Esc` on laptops).

---

## Notes on Web vs Android

- All keys, pins, and settings in `index.html` are stored locally in your browser's `localStorage` (never hardcoded in the repository).
- On laptops/desktops (`900px+`), navigation switches automatically to a clean top tab bar.
- Background screen-off execution while the app is closed only runs in the Android APK.
