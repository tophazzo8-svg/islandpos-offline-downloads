# IslandPOS Offline 1.1.0 (pilot)

**For licensing and physical pilot testing only. Not ready for live deployment.**

Version 1.1.0, app id `com.islandpos.offline`, installs next to the normal IslandPOS app and over 1.0.x (keeping its data).

## New: offline business licences
- Downloading the app does not activate a business. A new business is **Awaiting activation**: it can be set up, but cannot open a
  shift, record sales or payments, or take customer orders.
- The owner sends IslandPOS a licence request (file, text or QR code) and pays outside the app; IslandPOS returns a signed licence file
  or activation code. It is checked on the tablet with no internet.
- Monthly and yearly plans, by calendar date. Renewals need no reinstall and keep paid time.
- Paired tablets share the licence; each verifies it. Backups include it.
- After expiry your records stay available: reports, backup, restore, and closing what is open. New sales wait for renewal.
- A clock moved backwards is noticed. There is no free trial and no remote revocation.

**Updating from 1.0.x:** the business returns to Awaiting activation until a licence is imported. Back up first.

## Carried over from 1.0.1
One customer order makes one tab, records are never decided by tablet clocks, local network diagnostics and manual address, printer
test, portable backups.

## Not tested on real hardware
Real tablets, Bluetooth printer, venue Wi-Fi, customer phones, a full test shift, the migration rehearsal. Work through
`PHYSICAL_TEST_CHECKLIST.md`; limits are in `KNOWN_LIMITATIONS.md`; installing and activating are in `INSTALL_ON_TABLET.md`.
