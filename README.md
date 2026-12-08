# NPRO QUOTE – customer quotation app

Installable web app for NISAN ELECTRONICS office staff and NPRO dealers to send professional quotations to end customers.

- **QUOTE** (staff and dealers): https://nproscalesai-sudo.github.io/npro-quote/
- **QUOTE MASTER** (owner only): https://nproscalesai-sudo.github.io/npro-quote/master.html

This app is completely separate from NPRO PARTNER (dealer purchase orders). It holds only end-customer prices, never dealer prices.

## Files
- `index.html` – QUOTE app (contains no prices)
- `master.html` – QUOTE MASTER shell (contains no prices or users; data stays on the owner's device)
- `quote-data.json` – price list, locked per registered device
- `backup/master.json` – encrypted QUOTE MASTER cloud backup
- `manifest*.json`, `sw.js`, `icon-*.png` – home-screen icons and offline support

All files are updated by **QUOTE MASTER → PUBLISH → Publish to GitHub now**.
