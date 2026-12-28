# PC & Keyboard Asset Scanner

A static, browser-only scanner for collecting PC/monitor serial numbers and keyboard QR values.

## Workflow
1. Enter Location / Lab and Room number.
2. Start scanning and capture the monitor / PC 1D barcode. Accept it or skip it.
3. Capture the keyboard QR code. Accept it or skip it.
4. The completed PC entry appears in the table. Repeat for the next PC.
5. Download the table as CSV before leaving the page.

## Temporary data only
Records are held only in JavaScript memory while this page is open. The app does not use localStorage, cookies, a database, or a server to save scan records. Refreshing, closing the tab, or navigating away clears all unsaved records. Download the CSV to keep a copy.

## GitHub Pages deployment
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. Open the published HTTPS URL and allow camera access.

Camera access requires HTTPS (GitHub Pages provides HTTPS) or localhost. The ZXing-WASM decoder is embedded in the HTML.
