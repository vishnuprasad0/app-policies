---
layout: default
title: Sammanam Privacy Policy
---

# Privacy Policy — Sammanam (സമ്മാനം)

**Last updated:** 2026-12-24  
**Package ID:** `com.appmavens.sammanam`

Sammanam ("the app") is a phone-first gift-money and gold ledger for family functions (weddings, housewarmings, panapayattu, and other events), designed around local storage paired optionally with your family's own Google Sheet in Google Drive — with no developer accounts, ads, or trackers.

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
- **Sync state (when connected to your family's Google Sheet):** your signed-in Google email address, the spreadsheet ID created by the app, a randomly generated local device ID (UUID), and sync timestamps.

## 3. Your family's Google Sheet (optional sync)

Sammanam saves every entry on your phone first and never waits for the network while recording gifts at a function, so you can also use it without signing in.

When you connect **Family Google Sheet** in onboarding or Settings:

- Sammanam asks Google Sign-In for a single non-sensitive OAuth scope: `https://www.googleapis.com/auth/drive.file`.
- With `drive.file`, Sammanam can **only access the Google Sheet it creates itself** (named `Sammanam` or `Sammanam — <household name>`). It cannot list, read, modify, or delete any other files in your Google Drive.
- Your ledger rows (functions, families, gift entries, balances, and household name) mirror directly between your phones and your family's Google Sheet over HTTPS. Nothing passes through any third-party or developer server.
- Your Google email address is shown so you know which account owns the sheet, and is cleared when you sign out.

## 4. Sharing and data export

When you explicitly tap **Share** on a function or family, or **Export data** in Settings:

- Sammanam generates PNG summary cards or portable backup files (JSON or CSV) on your device and hands them to the Android/iOS share sheet so you can send or save them where you choose.
- Nothing is shared automatically.

## 5. Device permissions

Sammanam requests only one Android manifest permission:

- `INTERNET` — used solely when you sign in to Google, sync or restore your family's Google Sheet, or tap **Open family Google Sheet**. Entering gifts and viewing balances always runs locally and never triggers or waits for network requests.

Sammanam does **not** request access to your Contacts, Location, Camera, Microphone, Call logs, or broad external storage.

## 6. Deleting and exporting your data

- **Export:** You can export your full ledger at any time from Settings (as JSON or CSV), or mirror it to your own Google Sheet.
- **Delete on your phone:** You can delete individual functions, families, or entries inside the app, or remove all local data by clearing the app's storage or uninstalling Sammanam.
- **Delete from Google Drive:** Sign out in Settings to disconnect the app, and delete the `Sammanam` spreadsheet directly in your Google Drive if you no longer want a cloud copy.

## 7. Contact

For questions or privacy requests, open an issue at <https://github.com/vishnuprasad0/app-policies/issues> or contact the developer at the support email listed on the Google Play store page.
