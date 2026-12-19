# Mustafa Warehouse Pro

Mobile-first installable PWA companion for Android.

## Deploy on GitHub Pages (phone only)
1. Upload **all files** in this folder to the root of your GitHub repository.
2. Make sure the main file is named exactly `index.html` (not `index (1).html`).
3. Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Wait for the Pages URL, then open it in Chrome on Android.
5. In Chrome menu (⋮), choose **Install app** or **Add to Home screen**.
6. Open the installed app and allow camera permission when prompted.

Camera scanning requires HTTPS and browser camera permission. The scanner library is loaded from a CDN, so first load needs internet.

## Important limitations
This is a standalone personal companion. It opens the official Babylon pages and provides camera barcode capture plus local checklists. It does NOT authenticate to Babylon, access private APIs, submit Item QC, create/receive STNs, assign picker tasks, confirm picking, or update inventory. Those actions require an approved integration from the system owner. Do not store credentials, OTPs, customer details, or confidential warehouse data in this app.
