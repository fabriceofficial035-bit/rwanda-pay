CHANCE RWANDA PAY
=================

This project is a responsive website and installable Progressive Web App (PWA).
It is a demonstration only. It does not connect to banks, MTN MoMo, Airtel Money,
card networks, or any payment provider. All balances and transactions are simulated
and stored locally in the browser on the device.

PROJECT FILES
-------------
index.html   Main app and website screens
style.css    Responsive visual design
script.js    Demo wallet behaviour and local storage
manifest.json PWA installation metadata
sw.js        Offline app-shell caching
icon.svg     App icon

HOW TO OPEN
-----------
1. Extract the ZIP file into a folder named ChanceRwandaPay.
2. Open index.html in a browser to preview the website interface.
3. For PWA installation and offline support, publish the folder to an HTTPS
   static host (for example GitHub Pages) or run it from a local development
   web server. Service workers do not work from a file:// address.
4. On Android Chrome, open the hosted website, use the browser menu, then
   choose "Install app" or "Add to Home screen" if offered.

TESTING
-------
Starting demo balance: 10,000 RWF
Try adding demo money, recording a demo transfer, creating a payment request,
refreshing the page, and exporting transaction history as CSV.

IMPORTANT SAFETY / PRODUCTION LIMITS
------------------------------------
- Do not use this prototype to accept real payments.
- Do not collect real card numbers, PINs, passwords, or bank credentials.
- Local browser storage is not secure or authoritative for money.
- Real payments require a properly designed backend, authentication, transaction
  ledger, fraud controls, provider integrations, testing, and regulatory review.
- Before offering a real payment service in Rwanda, consult qualified legal,
  security, and financial professionals and the relevant authorities/providers.
