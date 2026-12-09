# Changelog

All notable changes to this project are documented here. Versions follow the in-app version (`APP_VERSION` in `app.js`, `CACHE_NAME` in `sw.js`).

## v1.15.1 — 2026-12-09

### SMS inbox: debit first, labelled Dr / Cr
- On each SMS card the two account boxes now follow the voucher order used everywhere else: **Dr** line first, then **Cr**, each labelled.
  - Payment: **Dr** Paid to / expense, **Cr** Bank / card (··1234).
  - Receipt: **Dr** Bank / card (··1234), **Cr** Received from / income.
- If Payment/Receipt is not chosen yet, the boxes show without Dr/Cr until it is. Posting is unchanged.

## v1.15.0 — 2026-11-29

### Quicker SMS paste, and narration for SMS entries
- **Paste copied SMS** is now also on the Daily Receipts & Payments screen: copy a bank SMS, open Finance, tap it — the SMS inbox opens with the message added.
- **Android app-icon shortcut:** long-press the Calendar App icon → **Paste bank SMS**. If the app is locked, it pastes right after you unlock. (Drag it to the home screen for a one-tap button.)
- **Narration** box on every SMS card. What you type becomes the transaction's description, followed by the bank reference (e.g. "Tea and snacks for audit team · Ref 433077770001 · via SMS"); left blank, the party name is used as before. Saved as you type; shown on posted messages.
- No new permissions: the app still reads only what you copy, share or import, so the Android app stays within Google Play's SMS policy.

## v1.14.0 — 2026-11-29

### Import bank SMS from an SMS Import / Export backup
- SMS inbox → **Import SMS backup (.zip)** reads a backup made with the open-source **SMS Import / Export** app (github.com/tmo1/sms-ie): the `messages-YYYY-MM-DD.zip`, the `messages.ndjson` inside it, or a pre-2.0 `.json` export. Only the message list is read; MMS attachments are skipped.
- Keeps **received** SMS that look like bank / UPI / card **transactions**: amount + debit/credit + your account/card number or a reference. OTPs, offers and sent messages are left out.
- Shows how many were found and their date span; pick **From / To** dates and import. Each message's own received time is used when the text has no date.
- Messages already in the inbox (same reference or same text, whatever their status) are skipped, so a later backup covering the same period can be imported safely.
- The sender ID (e.g. VM-SBIUPI) is now kept and shown on each message.
- Parser: card spends now pick up the merchant after "on" (e.g. "…Card XX4321 on AMAZON").

## v1.13.2 — 2026-11-27

### SMS inbox keeps every message
- Nothing is removed automatically any more. Each message stays, with its original text, tagged **To be processed**, **Posted** or **Ignored**; tabs filter by tag (with counts) or show **All**.
- A message leaves the inbox only when you delete it (🗑, with confirmation). Deleting a posted message keeps the transaction it created.
- **Ignored** messages can be **restored** to To be processed. If a posted message's transaction is later deleted from the accounts, the message says so and offers **Process again**.
- Posted messages show the voucher they created (Dr / Cr accounts).
- Messages posted or ignored in v1.13.0–v1.13.1 had their text cleared at the time; their details (amount, date, party, reference) are still shown.

## v1.13.1 — 2026-11-27

### SMS inbox: copy instead of share
- Google Messages and many other SMS apps have no **Share** for a single message (only Copy, Forward, Delete). New **Paste copied SMS** button at the top of the SMS inbox: long-press the bank message → **Copy**, open the inbox, tap the button. Select several messages before copying to bring them in together.
- Messages copied together one per line are split into separate entries; a single multi-line alert stays whole.
- Text that doesn't look like a bank SMS asks before it is added. If the clipboard can't be read, the manual paste box opens.
- Android uses the official @capacitor/clipboard plugin; Windows reads the clipboard directly.

## v1.13.0 — 2026-11-27

### SMS inbox: bank alerts → transactions in one tap
- **Android:** in your SMS app, long-press a bank / UPI / card message → **Share** → **Calendar: SMS inbox**. Several messages can be shared together. Shared while the app is locked, they wait and move in after you unlock. No SMS permission is used: the app sees only what you share.
- **Any platform:** side menu → **SMS Inbox**, or **SMS inbox** in Daily Receipts & Payments → *Paste SMS text*.
- Each message is read for amount, Payment/Receipt, date (from the message, so yesterday's alert posts on yesterday), your account or card (last 4 digits), the party (UPI ID, merchant or name) and the UPI/IMPS/UTR reference. Anything can be corrected on the card.
- **Map once:** choose the bank/card account for "··1234" and the ledger account for a party (e.g. swiggy@icici → Food Expenses) once; every waiting and future message with the same account or party fills in by itself.
- **Post all ready** posts every complete message as a Receipt (Dr Bank, Cr party) or Payment (Dr party, Cr Bank) voucher in one go. Optional: post unmapped parties to **Suspense A/c** and reclassify later.
- **Privacy:** OTP and verification-code messages are never saved. The original SMS text is kept only until the message is posted or ignored. The reference number is kept so the same SMS shared again is skipped.
- Parser checks for SBI, HDFC, ICICI, Axis and Kotak formats, credit-card spends, NEFT credits and refunds run with the storage tests (`npm run test:sms-parser`).

## v1.12.0 — 2026-11-27

### Finance entries on the right date
- **Fix:** tapping a past day in the month grid and then the header (or side-menu) **Finance** or **Notes** shortcut opened today instead of the tapped day, so a forgotten entry for yesterday was posted on today's date. The shortcuts now open the day you are looking at: the Day view's date, else the single selected/tapped day, else today.
- The Daily Receipts & Payments window now shows the **entry date** as an editable field with previous/next-day buttons, and warns when an entry is back-dated or future-dated. Changing the date while editing an entry moves that entry to the new date when saved.

### Programme details come from tags
- The free-text "Programme Title / Details" box (with its drop-down of earlier titles) is gone. Select **at least one tag**; the first four selected tags, in the order the tag picker shows them, become the programme details (e.g. "Offline, ICAI, Bengaluru, AITT"). A live preview above the tag picker shows the result. The value is still stored as the schedule's title, so it shows everywhere schedules are listed.
- Editing an older schedule rebuilds its programme details from its tags when saved.

### Compact buttons in Add / Edit Schedule
- The bottom buttons (Delete, Delete batch, Cancel, Save) are now one row of equal, compact buttons pinned to the bottom of the form on phones, with shorter labels; on desktop the deletes sit left and Cancel/Save right, all the same size. On very narrow phones the delete buttons show icons only.

## v1.11.0 — 2026-11-19

### Language & Place (side menu → Settings)
- **Calendar language:** English (default), Tamil names in English letters, Hindi, Bengali, Marathi, Telugu, Tamil, Gujarati, Kannada and Malayalam. Changes the Panchang (tithi, nakshatra, rasi, Pradosham, Ekadasi), moon labels and weekday names, in each language's own script and regional terms (e.g. Gujarati Sud/Vad, Punam, Agiyaras; Telugu Padyami; Malayalam Aswathi, Medam). Menus stay in English. Times keep 0-9 digits.
- **Place:** 38 State/UT capitals and large cities. The Panchang is computed for sunrise/sunset there. Choosing a language suggests its home city (Tamil → Chennai, Malayalam → Thiruvananthapuram, Hindi → New Delhi …).
- The settings screen previews today's Panchang before saving.
- English now uses the pan-Indian forms (Shukla Dashami, Krittika, Mesha (Aries)); the earlier Tamil-style names are the "Tamil names in English letters" option.
- Words are in `panchang-i18n.js`; the calculation in `panchang.js` returns positions only.

## v1.10.0 — 2026-11-19

### Panchang in a date's details
- Tap a date (phone) or open the **Day** view (all screens) to see the day's **Tithi**, **Nakshatra** and **Rasi**, each with the time it changes and what follows, plus sunrise and sunset. **Pradosham** (Soma/Shani Pradosham on Mondays/Saturdays), **Ekadasi**, **Pournami** and **Amavasya** are highlighted. The month grid itself stays uncluttered; hovering the moon shows a one-line summary.
- Names in Tamil usage: Valarpirai/Theipirai Prathamai … Chathurdasi, Pournami, Amavasya; Ashwini … Revathi; Mesham … Meenam.
- Rules: tithi, nakshatra and rasi at local sunrise; Pradosham when Thrayodasi runs at sunset. Sidereal positions use the Lahiri (Chitrapaksha) ayanamsa (23.857092° at J2000, 50.28″/year). Sunrise/sunset for Chennai.
- Computed offline with astronomy-engine 2.1.19 (MIT, bundled in `vendor/astronomy`); logic in `panchang.js`. Checked against published Panchangs: tithi end times within ~2 minutes.

## v1.9.0 — 2026-11-18

### The moon for every day
- Every day in the month grid now shows the moon's face as it looks that day: a dark disc at new moon (Amavasya), a growing crescent lit on the right, half at first quarter, white disc at full moon (Pournami), then waning, lit on the left. Hover (or tap the day on a phone) for the phase and how much is lit, e.g. "Waxing crescent · 14% lit"; on new/full moon days the exact time is shown.
- Illumination from the Moon's phase angle (Meeus, *Astronomical Algorithms*, ch. 48), taken at local noon; exact new/full moons as before (ch. 49).

### Government of India holidays (2026 and 2027)
- The 17 gazetted holidays for Central Government offices (Delhi/New Delhi list) are marked: red date and the holiday's name in the cell; on a phone, a red date with a red bar, and the name in the day panel. 🇮🇳 marks Republic Day, Independence Day and Gandhi Jayanti.
- Data in `holidays-in.js`, from DoPT O.M. F. No. 12/2/2023-JCA dated 03.07.2025 (2026) and dated 16.07.2026 (2027). Central Government offices outside Delhi replace 3 of these with holidays chosen by their State capital's coordination committee, and State Government holidays differ. Each new year is added once its O.M. is issued.

## v1.8.0 — 2026-11-18

### Moon phases in the month view
- The month grid marks **new moon (Amavasya)** with a black disc and **full moon (Pournami)** with a white disc, on the local date on which the exact phase falls. Hover (or tap the day on a phone) for the exact time, e.g. "Full moon (Pournami) · 8:23 pm".
- Computed offline in `moon-phase.js` (Meeus, *Astronomical Algorithms*, ch. 49), accurate to about a minute; checked against the book's worked example and published 2026 dates.
- The date is the astronomical one in the device's time zone. Panchang calendars that count tithi at sunrise can occasionally show Amavasya/Pournami a day apart.

## v1.7.2 — 2026-11-01

### Backup PIN typed on a non-English keyboard
- A backup that restored fine on one machine reported "Incorrect Security PIN" on a Windows PC with the same PIN. One likely cause is keyboards for Indian languages, which can type digits that look like 0-9 but are different characters (Tamil ௧௮௦, Devanagari १८०, full-width １８０), hidden behind the password dots.
- Restoring now also tries the typed PIN with such digits converted to 0-9 and with surrounding spaces removed.
- Every PIN box warns while you type if the keyboard is producing non-English characters.
- When decryption fails, the message says why: a different PIN, non-English characters, or (with the technical error) a problem that has nothing to do with the PIN.

## v1.7.1 — 2026-11-01

### Restoring a backup onto a device with its own PIN
- Restoring asks for the backup's PIN, but the device kept unlocking with its own PIN, and the lock screen said "Incorrect Security PIN" when the backup's PIN was tried. Nothing was wrong with the backup.
- After such a restore the app now says so plainly and offers to switch the device to the backup's PIN, confirmed with the device's current PIN, so one PIN works on every device. Fingerprint unlock (Android) is re-linked to the new PIN.

## v1.7.0 — 2026-11-01

### Windows app
- `desktop/`: the same app packaged for Windows with Electron, installed with a normal setup program (per user, no admin rights needed).
- Data lives in the program's own storage under `%APPDATA%\Calendar App`, not in a browser. As on Android, every change is also copied to a private folder there, and a daily backup goes to **Documents › SRGCalendar** (last 14 days). If the program's storage is found empty, the private copy is put back before unlock.
- Uninstalling keeps the data. Only one copy of the program can run at a time, so two windows never write the database at once.
- **Print** works (Windows print dialog). **Save PDF** writes to Documents › SRGCalendar › Reports; **Share PDF** saves there and opens File Explorer with the file selected. Exports go to Documents › SRGCalendar › Exports.
- Fingerprint unlock is Android-only; on Windows unlock with the PIN.
- *Windows App* (GitHub Actions) builds `CalendarApp-Windows-Setup-v….exe` on every push and publishes it as a release. The installer isn't code-signed, so Windows SmartScreen shows "Windows protected your PC" the first time: **More info → Run anyway**.

## v1.6.1 — 2026-11-01

### Day panel "Add Schedule" keeps a multi-date selection
- With several dates selected, the **Add Schedule** buttons in the day panel under the calendar used to clear the selection and add a schedule for that one day only. When the highlighted day is part of the selection they now read **Add for N dates** and open the form with all selected dates, as **Apply Tags & Schedules** does.

## v1.6.0 — 2026-11-01

### Share reports as PDF
- **Reports** have **Share PDF** and **Save PDF** next to Generate. **Print / Export Monthly Calendar** has Share, Save and Print choices (the choice is remembered).
- Share opens the Android share sheet (WhatsApp, Gmail, Drive, a printer app...). Save writes to **Documents › SRGCalendar › Reports**. In a browser, Share uses the browser's share sheet where it exists, otherwise downloads.
- PDFs are A4 (the wall-calendar grid is landscape), with page numbers. Pages break between rows, cards and headings, never through them. Content wider than the page is shrunk to fit.
- Made fully offline with bundled jsPDF 4.2.1 and html2canvas 1.4.1 (`vendor/pdfgen`), loaded only when a PDF is made. Pages are images, so PDF text can't be selected or searched.
- The Android app hides **Print**: its WebView has no print support.

### Swipe between months
- Swipe left or right on the month grid or the 30-day month table to go to the next or previous month. Taps, long-press selection and vertical scrolling are unchanged; a table that can still scroll sideways scrolls instead.

## v1.5.2 — 2026-10-31

### Fingerprint unlock in the Android app
- The Android WebView has no WebAuthn, so the app now uses the phone's own fingerprint prompt (`@capgo/capacitor-native-biometric`).
- Turning it on asks for the Calendar PIN once and stores it encrypted by an Android Keystore key that only a live fingerprint scan can use (BiometricPrompt bound to a CryptoObject). A fingerprint unlock then runs the normal PIN unlock; the data key, envelope and recovery key are unchanged.
- **Use Calendar PIN** on the fingerprint sheet goes straight to the PIN box without prompting again.
- Change Security PIN asks for one fingerprint to re-link the new PIN. Forgot PIN turns fingerprint unlock off.
- If fingerprints on the phone are added or removed, Android discards the key: the app turns fingerprint unlock off and asks for the PIN.

### Labels
- The side menu said "v1.4.2 • Encrypted Offline PWA" and the About screen "v1.4.2 (PWA)" while the header showed the real version. Every version label now comes from `APP_VERSION`; the menu shows "v1.5.2 • Encrypted" and About shows Android app or Browser app.
- The Android app hides **Install / Update App**: updates come as a new APK.

## v1.5.1 — 2026-10-31

### Fix: Backup & Restore window could not scroll
- The window body had no scroll rule, so on a phone everything below the first screen (Full Backup, Restore, .db, snapshots) was unreachable. Modal bodies now scroll inside the card.

## v1.5.0 — 2026-10-31

### Android app (Capacitor) with storage the browser can't wipe
- **Why:** on 31 Oct the browser cleared the PWA's storage (most likely low phone storage; the app had not asked for persistent storage). Every schedule and transaction since the last manual backup was lost, together with the local snapshots, which lived in the same storage.
- **Android app:** the same web app, packaged with Capacitor (`com.srathinagiri.calendar`). Its storage belongs to the app, not to Chrome, so clearing Chrome or low disk space no longer touches it.
- **Private copy:** `native-store.js` copies every committed IndexedDB write to app-private files. If IndexedDB is ever found empty while the copy has data, it is put back **before** the app starts, and a notice says so after unlock.
- **Phone backup folder:** a few seconds after changes, and when the app goes to the background, a single-file backup is written to **Documents › SRGCalendar** (`SRGCalendar-latest.srgbak` plus one per day, last 14 kept). It survives uninstalling the app. An empty database is never written as a backup.
- **Backup & Restore** has a new *Automatic phone backup* card: last backup time, **Back up now**, **Restore from .srgbak file**.
- **Exports** (.zip, .db, recovery kit) are saved to **Documents › SRGCalendar › Exports**, because the Android WebView ignores browser downloads.
- Everything copied is the app's already-encrypted data; nothing is decrypted to make the copies.
- **PWA:** now asks the browser for persistent storage (`navigator.storage.persist()`). The Android app does not register the service worker.
- **Fingerprint unlock is not available in the Android app yet** (the WebView has no WebAuthn). Unlock with the PIN.
- Build: `npm run sync`, then Android Studio, or push and let *Android APK* (GitHub Actions) build a signed APK and publish it as a release. The release key lives only in repository secrets.

## v1.4.2 — 2026-10-25

### Searchable account picker in the finance form
- The Debit and Credit account fields are now search boxes instead of a long drop-down. Type any part of a name ("sbi", "bank", "fee") or a type ("asset", "expend"), and the matching accounts appear instantly with the matched letters highlighted and each account's type shown. Names that start with what you typed come first.
- Tap a suggestion, or use ↑/↓ and Enter (Enter alone takes the top match; Esc cancels). **+ Add new account** is always at the end, pre-filled with what you typed.
- Your current choice only changes when you pick something. Esc or tapping away keeps it. If you tap Save with half-typed text that matches no account, the app asks you to pick from the list instead of guessing. An exactly typed name is accepted without picking.
- On phones, Debit and Credit stack vertically so the list uses the full width. The input uses a 16 px font so the browser doesn't zoom in on focus.

## v1.4.1 — 2026-10-21

### Lock screen: Calendar PIN vs. phone PIN
- Android's fingerprint pop-up has its own **"Use PIN"** button, which opens Android's white "Verify it's you" page. That page asks for the **phone's screen-lock PIN**, so typing the Calendar PIN there fails.
- New **Use Calendar PIN instead** button on the fingerprint card. It moves focus to the Calendar PIN box and stops the automatic fingerprint prompt for the rest of the session. Tapping the fingerprint card still works and turns automatic prompting back on.
- A short hint under the PIN box explains the difference. It shows only when fingerprint unlock is set up.

## v1.4.0 — 2026-10-21

### Envelope encryption: the data key never changes again
- **Why:** until now the database, snapshots and attachments were encrypted directly with a key derived from the PIN. Every PIN change or re-salt had to re-encrypt everything, and the fingerprint token, database and attachments could drift onto different keys (the v1.3.9–v1.3.13 lock-out).
- **Now:** a random 256-bit **data key** encrypts the data once (new database header `SRGE3`). The PIN (PBKDF2-SHA256, 600,000 iterations, its own salt), the fingerprint token and the Emergency Recovery Key each only **wrap** that same key. The wrapped keys live in IndexedDB (`srg_key_envelope`, `srg_recovery_vault`), with a small localStorage cache that is dropped if it can't be kept current.
- **Change Security PIN** re-wraps the data key only. No data is re-encrypted; fingerprint unlock and the recovery key keep working.
- **Forgot PIN** (recovery key) sets a new PIN the same way. Data, fingerprint link and the recovery key itself are unchanged.
- **Automatic upgrade** at the first PIN unlock: a data key is created and everything readable under any key the PIN (or the key in memory) can derive is re-encrypted under it in **one transaction**. Items no key opens are left untouched and reported. Nothing is deleted: the previous database file and recovery vault are kept as `srg_legacy_active_sqlite` / `srg_legacy_recovery_vault`. A new recovery key is shown (the old vault wrapped an old key), and fingerprint unlock must be enabled once more.
  - If the PIN only opens a snapshot (the live file is under the fingerprint key), the upgrade waits instead of replacing newer data with older: saving is paused, and unlocking with the fingerprint then **Change Security PIN** (the same PIN is fine) completes it.
  - Fingerprint unlock of not-yet-upgraded data still works; the upgrade happens at the next PIN unlock.
- **Integrity check after every unlock:** in the background, each attachment referenced by a schedule must open with the data key. Otherwise a warning names the count, and Diagnostics lists the items. Nothing is changed.
- **Backups unchanged:** encrypted exports still use a key derived from the PIN and the backup's own salt, so they restore with the PIN alone. Old `SRGE1`/`SRGE2` backups and `.db` files restore as before. Restoring an encrypted backup on a fresh device creates a new data key wrapped by the backup PIN, plus a new recovery key.
- Diagnostics shows the encryption scheme, data key id, recovery vault presence and the last integrity check.
- Locking the app now clears the "opened from snapshot, saving paused" state, which previously survived into the next unlock.

## v1.3.13 — 2026-10-21

### Clean Orphan Files removes unreadable old ticket copies
- Older versions saved each ticket a second time under a longer alias name. Copies left under a lost key were kept forever, because their names still contained the ticket's name, and every backup reported them as "could not be opened".
- Clean Orphan Files now also removes an alias copy, but only when the ticket's real file (`att_<id>`) exists **and opens** with the current key, **and** the alias itself does not open. Readable aliases, plain aliases, and aliases whose real file is missing or unreadable are always kept. The confirmation lists these separately.

## v1.3.12 — 2026-10-21

### Critical fix: app stuck at start-up when browser storage is full
- **Cause:** every app on `srathinagiri.github.io` shares one 5 MB `localStorage`. Another app (a game's saved replay) had filled it. The calendar's start-up write of its version number then threw `QuotaExceededError`, which stopped the whole script: no unlock, no menu actions, no updates.
- **Fix:** all 21 `localStorage` writes now go through `lsSet()`, which logs a failure, shows a one-time warning and carries on. Everything essential is in IndexedDB; `localStorage` only holds small caches and preferences.
- Verified: with `localStorage` filled to the last byte, the app starts, unlocks with the PIN and renders.

### Fix: PDF tickets showed a sad-face icon
- The viewer put PDFs in an `<iframe>` with a `data:` URL. The app's Content Security Policy blocks that, and Android Chrome has no in-frame PDF viewer anyway. PDFs are now rendered with the bundled PDF.js as page images (up to 10 pages, sized to the screen). If a PDF can't be rendered, the viewer points to **Download** instead.

## v1.3.11 — 2026-10-21

### Diagnostics
- New **Diagnostics** screen (side menu → Settings & Security). It shows the app version, offline cache, whether the database opens with the key in memory, and every error or warning from the session, captured from start-up (`diagnostics.js`). Phones have no visible console, so this replaces it.
- **Check attachments** lists each stored file (encrypted or not, and whether it opens) and how each ticket reference resolves (exact name, partial name, or not found). It is read-only, and each step has a timeout, so a hang shows up as a named step instead of a frozen screen.
- **Copy report** for sharing. File names are shortened so ticket numbers aren't exposed in full.

## v1.3.10 — 2026-10-21

### Fixes
- The attachment viewer no longer spins forever on a ticket it can't decrypt. Its fallback search used to return the still-encrypted bytes. The viewer now shows a clear message pointing to *Change Security PIN* (re-secure).

## v1.3.9 — 2026-10-21

### Critical fix: PIN rejected while fingerprint still works
- **Cause:** every PIN unlock re-encrypted the database with a fresh salt, but the fingerprint token kept the old key. Over time the fingerprint path (including a silent fallback to older snapshots) saved data under a key the PIN could no longer derive, and attachments ended up under a mix of keys.
- **Repair:** *Change Security PIN* now re-secures everything. It reads the database, snapshots and attachments under every key it can find (the in-memory key plus all PIN + salt combinations), re-encrypts them under one PIN-derived key, and resets the stale fingerprint link. Items no key can open are left untouched and reported, instead of aborting. You may enter the same PIN as the new PIN.
- **Prevention:**
  - PIN unlock no longer re-salts when the file is already consistent. When it must, it resets the fingerprint link instead of leaving it stale.
  - Forgot-PIN reset also resets the fingerprint link.
  - A fingerprint unlock that can only open an older snapshot now pauses saving, so stale data can never overwrite the main database.

### Backup fixes
- Unencrypted full backup no longer crashes with `atob … not correctly encoded` on attachments stored as raw bytes.
- An attachment that can't be read is skipped and listed, instead of failing the whole backup.
- Encrypted backups (full and DB-only) now ask for your PIN and use a key derived from it plus the backup's own salt, so they always restore with the PIN alone. The encrypted full backup also uses your PIN to open attachments stored under older keys.
- Emergency Recovery Key no longer fails with `exportKey … key is not extractable`. It checks that the PIN really opens the database and says so if it doesn't.

## v1.3.8 — 2026-10-21

### Financial statements (continuous books)
- New account type **Equity / Capital**. Record opening balances once as a Journal (e.g. Dr Bank, Cr Capital).
- The books never close: there is no financial year and no closing entries. Every balance is cumulative from the first entry.
- **Trial Balance** (as on a date): every account's Dr/Cr balance by type, with a check that debits equal credits.
- **Income Statement** (From–To): revenue less expenditure for the period, showing the surplus or deficit.
- **Balance Sheet** (as on a date): Equity / Capital, Liabilities and Assets. All revenue less expenditure up to that date appears as a computed *Accumulated surplus/deficit* under Equity (a virtual closing; nothing is posted), so the statement always balances.
- Accounts with no type still appear, flagged, on the side their balance falls, and a warning asks you to classify them.
- The **Account Ledger** now opens each period with an *Opening balance b/f* (everything before the From date), so period ledgers continue correctly.
- For the Trial Balance and Balance Sheet, the date filter shows a single **As on** date.

## v1.3.7 — 2026-10-21

### Chart of Accounts
- New **Chart of Accounts** (side menu → Daily Tools, or "Manage chart of accounts" in the finance form). Each account has a type: Asset, Liability, Revenue or Expenditure.
- On first load, every account name already used in your entries is added automatically as *Unclassified*, and names differing only in case or spacing ("cash ", "Cash") become one account. Stored entries are rewritten to the standard spelling.
- Rename an account, or merge a duplicate into another (e.g. "SBI" → "SBI Bank"). All existing entries are updated in one SQL transaction. A merge is refused if it would leave an entry that debits and credits the same account.
- Unused accounts can be deleted. Accounts that are in use can't be deleted.
- The finance form now picks debit/credit accounts from the chart (grouped by type) instead of free text, with an inline **+ Add new account…** option.

### Voucher types
- Added **Contra** (cash ↔ bank transfers) and **Journal** (non-cash adjustments) alongside Receipt and Payment, with a hint under the type explaining which side to debit/credit.
- Receipts/Payments/Net Flow totals now count only receipts and payments. Previously every non-receipt entry was counted as a payment.
- Saving is blocked, with a clear message, when the debit and credit accounts are the same, an account is missing, or the amount is zero.

### Ledger
- The ledger account dropdown comes from the chart (grouped by type), and the ledger header shows the account type.
- Ledger matching ignores case and stray spaces.
- Balances display as `₹x Dr` / `₹x Cr` instead of a signed number.

### Fixes
- Editing a transaction keeps its original creation time, so it no longer jumps to the end of the day's list.

## v1.3.6 — 2026-10-16

### Privacy / offline
- Font Awesome icons and the Plus Jakarta Sans font are now bundled under `vendor/` instead of loading from cdnjs and Google Fonts — opening the app no longer contacts any third-party server.
- Removed the sql.js CDN fallback; the WASM engine loads only from the app's own folder.
- Content Security Policy tightened to same-origin only (CDN hosts removed).
- Service worker now caches only same-origin GET requests and pre-caches the bundled fonts/icons.

### Finance
- Receipts, payments, ledger balances and travel/claim totals are summed in integer paise, removing floating-point drift (e.g. ₹0.10 + ₹0.20 now totals exactly ₹0.30).
- All amounts display with Indian digit grouping (₹1,23,456.78). Negative values display as `-₹…`.
- Saved transaction amounts are normalised to whole paise.

### Project
- Added `THIRD_PARTY_NOTICES.md`, `SECURITY.md`, `CHANGELOG.md` and `.gitattributes`.

## v1.3.5 and earlier

See the [commit history](https://github.com/SRathinaGiri/CalendarApp/commits/main).
