# Known limitations: IslandPOS Offline 1.1.0 (pilot)

This is a pilot build. It is ready for physical testing only, **not** for live trading.

## Not yet proven on real equipment
- Real tablets, a real Bluetooth printer, the venue Wi-Fi and a real customer phone have **not** been used with this build. It was tested
  with an Android emulator and with automated tests that simulate several tablets.
- The app shows **"Bluetooth printing: Not verified on physical hardware"** (Owner settings → Printer test) until you confirm the checklist.
- Automatic discovery of other tablets on real Wi-Fi is **not verified**. Typing the other tablet's address always works if the network lets
  devices talk to each other.
- The migration from your online IslandPOS has been rehearsed only against a simulated copy. The rehearsal on the real project has not been run.

## Licensing
- A licence cannot be cancelled remotely; expiry is the control.
- An offline device cannot prove the time. Clock changes are noticed where possible but cannot be fully prevented.
- A modified app or tablet database can get around any offline check. This is not DRM.
- Updating from 1.0.x: the business returns to **Awaiting activation** until a licence is imported (nothing is deleted).
- A tablet restored from nothing (no backup, no other tablet) is a new business and needs a new licence.

## Behaviour to know about
- **Orders on two tablets that cannot see each other**: both may print the kitchen ticket before they meet. They end up with one tab.
- **Clocks**: sales, payments, orders, tabs, clock-ins and print jobs are not decided by clocks, but menu and settings edits still are, and
  every time shown (reports, shifts) uses the tablet's clock. A red bar appears if two tablets' clocks differ by more than 2 minutes.
- **Printing** is never automatic after a failure: a person taps **Print now**. Nothing prints twice.
- **Customer ordering uses plain HTTP on the venue Wi-Fi.** Orders never leave the venue. Customers must not enter card or banking details
  (the page does not ask for any). Payment is taken at the bar.
- **Customers need the venue Wi-Fi** and at least one tablet with the app open. The ordering link contains that tablet's current address.
- The tablet screen is kept on while the app is open. If the app is closed or the tablet sleeps deeply, other tablets cannot reach it.
- Tablet-to-tablet traffic is encrypted. The database on the tablet is **not** encrypted at rest (rely on the screen lock and Android's own
  device encryption). Automatic backups kept on a tablet are not password-protected; manual backups can be.
- A tablet you remove from the group keeps the data it already had.
- Backups made on one tablet restore as a stand-alone tablet; pair it afterwards.
- No e-mail, SMS, WhatsApp or push notifications. Sign-up and password reset happen on the tablet (the owner PIN resets the password).
- Plan, billing and developer screens from the online version are present but unused.
- Android 17 asks for a "local network" permission, and tablets cannot connect until you tap **Allow**. Tried only on an Android 17
  emulator, not on a real Android 17 tablet.
- Some screens say "Settings → Tablets and sync". The section is under **Settings → Owner settings**.
- Sudden loss of power to a tablet has not been tested.
- The first start after installing takes about 10 to 30 seconds.

## What stays the same
Menu, tabs, orders, reports, receipt layouts, Bluetooth printing code, roles and PINs are the online app's own code and database rules.
The online IslandPOS is untouched and keeps working next to this app.
