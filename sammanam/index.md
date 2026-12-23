---
layout: default
title: Sammanam Privacy Policy
---

# Privacy Policy — Sammanam (സമ്മാനം)

**Last updated:** 2026-12-14  
**Package ID:** `com.appmavens.sammanam`

Sammanam ("the app") is an offline-first gift-money ledger for functions (weddings, housewarmings, panapayattu, and family events). It is built to keep your family's ledger on your phone without accounts, ads, or trackers.

## 1. No ads, no analytics, no developer servers

- Sammanam has **no ads** and **no ad SDKs**.
- Sammanam has **no analytics, telemetry, or crash-reporting SDKs**.
- Sammanam has **no backend server** operated by the developer. We cannot see, read, or recover your ledger.

## 2. Data stored on your device

All ledger data you enter is stored locally in a SQLite database (`sammanam.db`) on your device:

- **Functions:** event titles, event type, dates, places, host side, and notes.
- **Families:** names, house names (വീട്ടുപേര്), places, relations, optional phone numbers, notes, and expected-return rules.
- **Gift entries:** monetary amounts (stored as integer paise), gold weights (stored as integer milligrams), item descriptions, payment modes, notes, and timestamps.
- **App preferences:** selected language, theme mode, household name, default expected-return rule, gold display unit, and whether you have seen the welcome guide.
- **Sync state (if you use Google Drive sync):** your signed-in Google email address, the Drive spreadsheet ID created by the app, a randomly generated local device ID (UUID), and sync timestamps.

## 3. Optional Google Drive sync

You can use Sammanam indefinitely without signing in to Google or connecting to the internet.

If you choose to turn on **Sync with Google Drive** in Settings:

- Sammanam asks Google Sign-In for a single non-sensitive OAuth scope: `https://www.googleapis.com/auth/drive.file`.
- With `drive.file`, Sammanam can **only access the spreadsheet it creates itself** (named `Sammanam` or `Sammanam — <household name>`). It cannot list, read, modify, or delete any other files in your Google Drive.
- Your ledger rows (functions, families, gift entries, balances, and household name) are written directly from your phone to Google Sheets / Google Drive over HTTPS. Nothing passes through any third-party or developer server.
- Your Google email address is shown in Settings so you know which account holds the backup sheet, and is cleared when you sign out.

## 4. Sharing and data export

When you explicitly tap **Share** on a function or family, or **Export data** in Settings:

- Sammanam generates PNG summary cards or portable backup files (JSON or CSV) on your device and hands them to the Android/iOS share sheet so you can send or save them where you choose.
- Nothing is shared automatically.

## 5. Device permissions

Sammanam requests only one Android manifest permission:

- `INTERNET` — used solely when you sign in to Google Drive, run sync or restore, or tap **Open sheet in Drive**. Entering gifts and viewing balances never triggers network requests.

Sammanam does **not** request access to your Contacts, Location, Camera, Microphone, Call logs, or broad external storage.

## 6. Deleting and exporting your data

- **Export:** You can export your full ledger at any time from Settings (as JSON or CSV), or mirror it to your own Google Sheet.
- **Delete on your phone:** You can delete individual functions, families, or entries inside the app, or remove all local data by clearing the app's storage or uninstalling Sammanam.
- **Delete from Google Drive:** Sign out in Settings to disconnect the app, and delete the `Sammanam` spreadsheet directly in your Google Drive if you no longer want a cloud copy.

## 7. Contact

For questions or privacy requests, open an issue at <https://github.com/vishnuprasad0/app-policies/issues> or contact the developer at the support email listed on the Google Play store page.
