# Thaal PDF Reader

A PDF reader for phone and computer. Files are opened on the device and never uploaded.

The same app (the `www` folder) ships three ways. Pick the one that suits you:

| Way | What you get | What you need |
|---|---|---|
| A. Install from the browser | App icon on Android, iPhone, Windows, Mac; works offline | A free website host (2 minutes, no coding) |
| B. Let GitHub build it | `Thaal-PDF-Reader.apk` for Android and a Windows `Setup.exe` | A free GitHub account |
| C. Build on your own computer | Same APK / EXE | Node.js, and Android Studio for the APK |

---

## A. Install from the browser (easiest)

1. Go to **https://app.netlify.com/drop** (free; sign in with email or Google).
2. Drag the **`www` folder** onto the page. Netlify gives you a link such as `https://thaal-xyz.netlify.app`.
3. Open that link:
   - **Android (Chrome):** menu ⋮ → **Install app** (or **Add to Home screen**).
   - **iPhone (Safari):** Share button → **Add to Home Screen**.
   - **Windows / Mac (Chrome or Edge):** the install icon at the right end of the address bar, or Thaal's own ⋮ menu → **Install app**.

After installing, Thaal opens like a normal app and works without internet.
On a computer, an installed Thaal also appears in "Open with" for PDF files.

GitHub Pages, Cloudflare Pages or any https host works the same way. It must be **https**, or install and offline mode are switched off by the browser.

## B. Let GitHub build the APK and EXE (no tools on your computer)

1. Create a free account at **github.com** and make a **new repository** (for example `thaal`).
2. On the repository page choose **Add file → Upload files** and drag in **everything inside this folder**, including the hidden `.github` folder.
   - If your computer hides `.github`, open GitHub's web editor instead: press `.` on the repository page, then drag the folder in.
3. Open the **Actions** tab. The "Build apps" workflow starts by itself (or press **Run workflow**). It takes about 10 minutes.
4. Open the finished run and download, under **Artifacts**:
   - **Thaal-Android-APK** → contains `Thaal-PDF-Reader.apk`
   - **Thaal-Windows** → contains the installer (`Thaal PDF Reader Setup 1.0.0.exe`) and a portable `.exe` that runs without installing.

**Installing the APK on Android:** copy it to the phone, tap it, and allow "Install unknown apps" for your file manager when asked.
**Windows:** the EXE is not code-signed, so Windows SmartScreen may warn the first time: click **More info → Run anyway**.

## C. Build on your own computer

Install **Node.js LTS** from nodejs.org. Then, in this folder:

```bash
npm install
npm run desktop          # try the desktop app
npm run build:win        # Windows installer + portable exe, in dist/
npm run build:mac        # on a Mac: .dmg
npm run build:linux      # on Linux: .AppImage
```

For the Android APK, also install **Android Studio** (it brings the Android SDK and Java):

```bash
npm install
npm run android:init     # once: creates the android/ project and the app icons
npm run android:sync     # after every change in www/
npm run android:open     # opens Android Studio → Build → Build App Bundle(s) / APK(s) → Build APK(s)
```

To publish on the Google Play Store you need a signed release build (Android Studio → Build → Generate Signed App Bundle) and a Play Console developer account.

## Try it locally

```bash
npm run web              # then open http://localhost:8080
```

## What is in the folder

```
www/                 the app itself (open index.html through a web server)
  index.html         reader interface and logic
  lib/               PDF engine (pdf.js, Apache-2.0 licence)
  cmaps/ iccs/ standard_fonts/ wasm/   data the PDF engine needs for some files
  manifest.webmanifest, sw.js, icons/  makes it installable and offline
desktop/             Windows/Mac/Linux shell (Electron); handles "Open with Thaal"
assets/              icon and splash images used for the Android build
capacitor.config.json  Android build settings (Capacitor)
.github/workflows/build.yml  the automatic APK + EXE build
```

## Features

Open by button or drag-and-drop · password-protected PDFs · continuous scrolling · page jump ·
zoom (buttons, Ctrl + wheel, pinch) · fit width / fit page · rotate · night reading ·
thumbnails and table of contents · search with highlights · select and copy text · clickable links ·
document properties · remembers the last page of each file · keyboard shortcuts.

Not included yet: editing, annotations, signing, printing.

## Changing the app

- Name and colours: the `<title>`, the `.brand` text, and the colour values at the top of the `<style>` block in `www/index.html`; also `name` in `www/manifest.webmanifest`, `appName` in `capacitor.config.json` and `productName` in `package.json`.
- Icon: replace `assets/icon.png` (1024×1024), `desktop/icon.png` and the files in `www/icons/`.
- After changing anything in `www`, raise the version in `www/sw.js` (`thaal-v1` → `thaal-v2`) so installed copies pick up the update.
