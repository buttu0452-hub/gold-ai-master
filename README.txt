GOLD AI MASTER — prototype v0.1

Files:
- index.html: app screen
- manifest.webmanifest: installable web-app settings
- sw.js: service worker

Important:
This is a user-interface prototype. The TradingView chart is embedded, but BUY/SELL
signals, live price extraction, entry, stop loss, take profit and confidence are NOT
connected yet. TradingView's embedded chart does not automatically give this app
permission to read its price feed. A supported market-data API and tested signal
rules are required before showing real signals.

Next:
Upload all three files to the same GitHub repository, enable GitHub Pages, then
open the published HTTPS URL on Android. A PWA-to-APK packaging step comes after
the hosted version is verified.
