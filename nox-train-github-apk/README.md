# NOX Train — GitHub APK Builder

This package turns **NOX Train** (`www/index.html`) into a real installable Android `.apk` using **GitHub Actions** for free (no Android Studio or PC setup required).

## How to Build Your APK on GitHub (5 Minutes)

1. **Unzip** this folder on your phone or computer.
2. Go to [github.com](https://github.com) and create a **New Repository** (e.g. `nox-train`).
3. Upload **all files and folders** from inside this ZIP to that repository—making sure you keep the exact folder paths:
   - `package.json`
   - `capacitor.config.json`
   - `www/index.html`
   - `.github/workflows/build-apk.yml`
4. Open the **Actions** tab in your GitHub repository.
5. Click **Build NOX Train APK** (it runs automatically when you upload/push, or tap **Run workflow**).
6. Wait ~2–3 minutes until the green checkmark appears, scroll down to **Artifacts**, and download **NOX-Train-APK** (unzip it to get `app-debug.apk` and install on your Android phone).
