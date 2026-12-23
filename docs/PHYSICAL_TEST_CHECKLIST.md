# Physical pilot checklist: IslandPOS Offline 1.1.0 (pilot)

Nothing here has been marked as passed. Tick a box only when **you** saw it work on real tablets, a real printer and the venue Wi-Fi.
Write the date and the tablet names next to anything that fails, and keep this page. Keep the normal IslandPOS app for real trading.

Needs: 3 Android tablets, your Bluetooth receipt printer, venue Wi-Fi, one customer phone, one USB stick, a pen.

## 1. Install on three tablets
- [ ] Hash of the APK matches `SHA256.txt` (INSTALL_ON_TABLET.md)
- [ ] Installed on tablet A, B and C; each opens with Wi-Fi **and** mobile data switched off (airplane mode, then Wi-Fi off)
- [ ] Normal IslandPOS app still installed and still works

## 1b. Licensing (do this before anything that sells)
- [ ] A new business shows **Awaiting activation**; opening a shift and ringing a sale are refused
- [ ] **Save request file** / **Copy request** works; you can get it to the licensing computer
- [ ] Importing the licence file (and, on another business, the pasted activation code) activates it with internet off
- [ ] A changed or other business's licence is refused with a clear message
- [ ] After pairing, the other tablets show the same licence (Owner settings → Licence)
- [ ] A renewal imported on one tablet reaches the others
- [ ] Setting a tablet's date back shows a clock warning and refuses a new shift; correcting it clears it

## 2. Pairing on venue Wi-Fi
- [ ] Tablet A: owner signed up and licensed, **Owner settings → Tablets and sync → Set up tablet sync**
- [ ] A shows **Add a tablet** with an address and a 6-digit code; B joins with the code; A approves
- [ ] Same for C. B and C sign in with the owner password and PINs work
- [ ] The line at the top says **In sync with 2 tablets** on all three

## 3. Automatic discovery
- [ ] On the **Join this bar** screen of C, tablet A appeared in the list by itself (or note: it did not)
- [ ] Owner settings → **Local network diagnostics** on each tablet shows an address, "Local server running", and the other two as reachable
- [ ] **Connection test** shows "reached" for both other tablets

## 4. Manual address fallback
- [ ] On a tablet that is not yet in the group, type A's address by hand, press **Test connection** (it says reached), then join with the code
- [ ] Switch automatic discovery off if you can (a guest Wi-Fi with isolation turned on): the connection test explains the problem in words

## 5. Independent sales on several tablets
- [ ] Open a tab and ring items on A, a different tab on B and another on C at the same moment
- [ ] After a few seconds every tab appears on every tablet, with the right items
- [ ] Take a payment on each tablet at the same moment; the three payments appear on all three, once each

## 6. Disconnect and reconnect a tablet
- [ ] Turn Wi-Fi off on B; keep selling on B (a tab, a payment) and on A
- [ ] The line on B says **Working alone**
- [ ] Turn Wi-Fi back on: both tablets' work is on both within about 30 seconds, nothing lost or doubled

## 7. Turn off the coordinator
- [ ] Note which tablet says it is the temporary coordinator (diagnostics)
- [ ] Close the app on it (or switch it off); the others keep selling and show another coordinator within a minute
- [ ] Turn it back on: it catches up, nothing lost

## 8. One customer order confirmed from two tablets
- [ ] Customer ordering on, a customer phone on the venue Wi-Fi opens the order page and places an order
- [ ] Switch Wi-Fi off on B and C. Confirm the same order on **both** (open a shift first)
- [ ] Switch Wi-Fi on: there is **one** tab for that order on every tablet, with the items once
- [ ] The Activity log says the order was confirmed on 2 tablets and one tab was kept; stock went down once
- [ ] Say what the kitchen printed (two tickets can come out if both tablets printed before meeting)

## 9. Receipts and kitchen tickets
- [ ] Pair the Bluetooth printer on one tablet (as in the normal app)
- [ ] Owner settings → **Printer test**: Test receipt, Kitchen ticket, Completed-sale receipt, Report sample all print and look right
- [ ] A real sale prints its receipt and its kitchen ticket with Wi-Fi/internet off

## 10. Printer unavailable
- [ ] Tick "Send through the print queue", switch the printer off, press Test receipt: it does not print and **1 print waiting** appears
- [ ] The same waiting job appears on the other tablets

## 11. Retry from another tablet
- [ ] Switch the printer on, tap **Print now** (from the tablet with the printer): it prints once
- [ ] On another tablet the job has disappeared; **no second copy** comes out
- [ ] With the coordinator tablet shut down while a job is waiting, another tablet can still print it

## 12. Customer ordering on a real phone
- [ ] A customer phone on the venue Wi-Fi scans the ordering QR code and sees the menu
- [ ] It places an order; a tablet shows it; the phone shows the order number and status
- [ ] The page never asks for card, bank or any payment details (payment is at the bar)
- [ ] Cellular data on the phone switched off: it still works on Wi-Fi

## 13. Backup
- [ ] **Back up now** with a password; copy the file to a USB stick; check the file size is not tiny
- [ ] Keep the password somewhere safe (it cannot be recovered)

## 14. Restore onto a clean tablet
- [ ] On a spare or wiped tablet: install the APK, **Join this bar or restore a backup → Restore a backup**, choose the file, enter the password
- [ ] The preview shows the right business and totals; restore; sign in; tabs, menu, staff, sales and totals match
- [ ] (It becomes a stand-alone tablet; pair it into the group again if you want)

## 15. Update without losing data
- [ ] Back up first. Install the next version over the top (do **not** uninstall): everything is still there

## 16. Controlled test shift
- [ ] Open a shift; trade as normal on all three tablets for 2 to 3 hours with real staff (a quiet period, the normal IslandPOS app also running for real sales)
- [ ] Close the shift on one tablet; the others agree

## 17. Reconcile
- [ ] Cash counted in the drawer = cash in the report ± what you expect
- [ ] Card slips = card in the report
- [ ] Number of tabs, total sales and report totals are the same on all three tablets
- [ ] Compare with the normal app's figures for the same period if you ran both

---
Result of the pilot (fill in): ☐ all items passed ☐ some failed (list them) ☐ not ready

Do not cancel any online service because of this checklist. Cancelling is a separate decision with its own list.
