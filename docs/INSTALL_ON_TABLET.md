# Install IslandPOS Offline 1.1.0 (pilot) on a tablet

This is a **pilot** build for testing on real tablets. Keep your normal IslandPOS app and your normal way of working. Do not use this
build for real trading until the checklist in `PHYSICAL_TEST_CHECKLIST.md` has been completed and you have decided it is ready.

The app is `IslandPOS Offline`, with its own app id (`com.islandpos.offline`). It installs **next to** the normal IslandPOS app and does
not touch it. Keep the normal IslandPOS app installed during the pilot.

## Before you start
- Use an Android tablet, Android 7 or newer (Android 13 or newer is best).
- Check the file first (see "Check the file" below). Install only a file whose SHA-256 matches `SHA256.txt`.
- Date, time and time zone must be right on every tablet (Android Settings → Date & time → set automatically).

## Way 1: USB cable from a computer
1. On the tablet: Settings → About tablet → tap **Build number** seven times (this turns on Developer options).
2. Settings → System → Developer options → turn on **USB debugging**.
3. Plug the tablet into the computer and accept the "Allow USB debugging" question on the tablet.
4. On the computer, with Android platform-tools installed, run:
```powershell
adb install islandpos-offline-1.1.0-pilot.apk
```
   (To update an existing install and keep its data add `-r`: `adb install -r islandpos-offline-1.1.0-pilot.apk`.)

## Way 2: flash drive (USB stick) or copying the file
1. Copy `islandpos-offline-1.1.0-pilot.apk` to the stick (or to the tablet's Downloads folder by cable).
2. Plug the stick into the tablet (use an adapter if needed) and open the **Files** app.
3. Tap the APK. If Android says it cannot install apps from this source, tap **Settings** and turn on **Allow from this source**
   (see "Install unknown apps" below), go back and tap the APK again. Tap **Install**, then **Open**.

## Way 3: download from GitHub Releases
1. On the tablet, open the release page in the browser (use the link or the QR code you were given).
2. Under **Assets** tap `islandpos-offline-1.1.0-pilot.apk`. Accept the download.
3. Open the downloaded file from the notification or the **Downloads** app and install it (see "Install unknown apps").
4. Also download `SHA256.txt` and check the file (below).

GitHub is only a place to fetch the installer. The installed app never contacts GitHub or the internet.

## Install unknown apps
Android blocks installing apps that do not come from the Play Store until you allow it for the app you are installing **from** (the
browser, the Files app, or your file manager):
Settings → Apps → *the app you are using* (Chrome, Files …) → **Install unknown apps** → turn on **Allow from this source**.
You can turn it off again afterwards.

## Check the file (SHA-256)
`SHA256.txt` holds the fingerprint of the real file. After downloading, compare.
- On a Windows computer:
```powershell
Get-FileHash .\islandpos-offline-1.1.0-pilot.apk -Algorithm SHA256
```
- On the tablet, a file-manager app that shows file hashes (checksum) works too.

The hash printed must be **exactly** the one in `SHA256.txt`. If it is not, delete the file and download it again. If it still does not
match, do not install it.

## First start
1. Open **IslandPOS Offline**. If Android asks to allow "Nearby devices" or notifications, allow them.
2. Choose **Create Business Account** (works with no internet), or **Join this bar or restore a backup**. A new business is
   **Awaiting activation** until you import a licence from IslandPOS (next section).
3. The first start takes about 10 to 30 seconds while the database is created; later starts take a few seconds.

## Activate your business
Installing the app is free to do; using it for your business needs a licence from IslandPOS. There is no free trial, and nothing is
activated automatically.

1. After **Create Business Account** you see **Awaiting activation**, with your business ID, a request code and today's date.
2. Choose **Monthly** or **Yearly** and the number of locations, then **Save request file** (or **Copy request**).
3. Send that file or text to IslandPOS however suits you, and arrange payment (for example CIBC or cash).
4. IslandPOS sends you a licence file or an activation code. On the same tablet, **import the file** or paste the code and press
   **Activate**. No internet is needed.

While you wait you can press **Set up my business first**: menu, staff, printer, tablets and backups all work. Selling stays off until
the licence is in.

**Your licence:** Owner settings → Licence shows the plan and the end date, and the app warns you before it ends. To renew, pay
IslandPOS and import the new file or code there. Nothing is reinstalled, and your other tablets receive it by themselves.

**If it ends:** you can still sign in, see sales and reports, back up, restore, renew, print, settle open tabs (pay, split or void, but
not add items) and close an open shift. You cannot open a new shift or take new sales or orders until you renew. No data is removed.

**Keep your tablet's date and time on automatic.** A clock set wrongly can stop a new shift from opening until you correct it.

## Add another tablet
On the first tablet: **Settings → Owner settings → Tablets and sync → Set up tablet sync**, then **Add a tablet**. On the new tablet
choose **Join this bar or restore a backup** and enter the code. Some screens in the app say "Settings → Tablets and sync": it is inside
Owner settings. If Android asks to allow local network or "Nearby devices" access, tap **Allow** on both tablets, or they cannot
connect.

## Update later without losing data
1. **Make a backup first**: Settings → Owner settings → Backup and restore → set a password → **Back up now**. Copy that file off the
   tablet (USB stick or computer).
2. Install the new APK **over** the old one (Way 1 with `-r`, or open the APK and tap Install → **Update**). Do **not** uninstall first.
3. Open the app and check that your tabs, menu and the last sale are there. Update the tablets one at a time.

Every update has a new version number and a new file name. Android only accepts an update that is signed with the same key as the app
already installed (the same signer as this file).

## Warning: uninstalling erases the tablet's data
**If you uninstall IslandPOS Offline, that tablet's local database is erased** (menu, sales, tabs, staff, settings). Other tablets in the
group still hold their own copies, and a backup file can restore it, but only if one exists. Never uninstall to "fix" an install problem:
make a backup, or ask first. "Clear data" in Android settings does the same.

## Keep the normal IslandPOS app
Leave the production IslandPOS app installed and in use during the pilot. The two apps are separate: their own database, their own
sign-in, no sharing. Nothing done in IslandPOS Offline changes your online business.
