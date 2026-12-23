---
layout: default
title: Raseethu Privacy Policy
---

# Privacy Policy — Raseethu (രസീത്)

**Effective date:** 2026-12-14  
**Package ID:** `com.appmavens.raseethu`  
**Contact:** <https://github.com/vishnuprasad0/app-policies/issues>  

Raseethu is an offline-first bill, warranty, and vehicle document vault for Indian households. Your receipts, warranties, vehicle papers, and photos belong to you and stay on your phone unless you explicitly back them up to your own Google Drive or export/share them yourself.

---

## 1. No ads, no tracking, no Raseethu server

- **No account required:** Raseethu works fully offline with no sign-up or login wall.
- **No developer backend:** Raseethu does not operate any backend server and never uploads your bills, documents, or photos to developer-controlled infrastructure.
- **No ads or analytics:** Raseethu contains no advertising SDKs, analytics trackers, crash-reporting telemetry, or third-party data brokers.

## 2. Information stored locally on your device

When you use Raseethu, the following data is stored privately inside the app's local storage on your device:

- **SQLite database (`raseethu.db`):**
  - Receipts: shop name, purchase date, total amount (in paise), optional GSTIN, invoice number, category, notes, and relative photo paths.
  - Products and warranties: product name, category, optional serial number, warranty months, start/expiry dates, extended warranty details, and notes.
  - Vehicle and personal documents: document type (insurance, PUC, driving licence, RC, or other), label, optional document number, vehicle name, issue/expiry dates, notes, and relative photo paths.
  - Sync state (only populated if you enable Google Drive backup): an app-generated install identifier (`device_id`), the Drive folder/index file IDs created by Raseethu, and last sync timestamps.
- **Receipt and document photos:** Stored in the app's private documents directory under `images/`. Photos are re-encoded as JPEGs (capped at 2000px on the long edge), which strips original camera EXIF metadata such as GPS location.
- **App preferences (`SharedPreferences`):** Selected UI language (`ml` or `en`), light/dark theme mode, reminder lead days, onboarding/permission prompt flags, and the Wi-Fi-only photo upload preference.

## 3. On-device text recognition and scanning

- **On-device OCR (`google_mlkit_text_recognition`):** Latin-script text recognition runs locally on your device to pre-fill shop names, dates, totals, GSTINs, and invoice numbers. Recognised text stays on your phone.
- **Document scanning (`google_mlkit_document_scanner` on Android):** Runs through Google Play Services' on-device ML Kit Document Scanner API when you choose "Scan receipt" (or falls back to the system camera/gallery picker).

## 4. Device permissions and how they are used

Raseethu explains why a permission is needed before prompting the operating system:

- **Notifications (`POST_NOTIFICATIONS` on Android 13+ / iOS local notifications):** Used solely to remind you before a product warranty or vehicle/personal document expires.
- **Exact alarms & boot receiver (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`):** Used to deliver expiry reminders at 10:00 local time and restore scheduled reminders after your phone restarts. If exact alarms are not granted, reminders automatically fall back to inexact delivery so the app remains usable.
- **Camera & Photo Library:** Used only when you actively choose to photograph, scan, crop, or select a receipt or document photo.
- **Network state & Internet access:** Used only when you explicitly sign in to and run optional Google Drive backup.

## 5. Optional Google Drive backup

Google Drive backup is completely optional and disabled until you explicitly sign in from **Settings**:

- **Minimal scope (`drive.file`):** Raseethu requests **only** the non-sensitive `https://www.googleapis.com/auth/drive.file` scope. Raseethu can access **only** the `Raseethu/` folder (`raseethu-index.json` and `images/`) that it created inside your own Google Drive — it cannot read, list, or modify any other files in your Drive.
- **Sign-in details:** Google Sign-In displays your Google account email and display name in Settings so you know which account holds your backup. Raseethu does not send your email to any third party.
- **Metered-network protection:** Photo uploads wait for an unmetered (Wi-Fi/Ethernet) connection by default; you can change this in Settings.
- **Sign out & revocation:** Signing out in Settings clears cached Drive authorization on your device. You can also revoke Raseethu's access anytime in your Google Account security settings and delete the `Raseethu` folder directly in Google Drive.

## 6. Exporting and sharing

When you export a vault archive (`.zip`), CSV summary, or JSON backup from Settings, or share a receipt from its detail screen, Raseethu prepares the file locally and hands it to your device's system share sheet. You choose where to save or send it.

## 7. Data retention and deletion

- Deleting a receipt or document inside Raseethu moves it out of your active vault (with a brief Undo option). If Google Drive sync is connected, the deletion syncs to your `raseethu-index.json` on the next sync.
- Uninstalling Raseethu removes the local SQLite database, stored photos, and preferences from your device.
- To delete cloud backups, delete the `Raseethu` folder inside your Google Drive.

## 8. Children's privacy

Raseethu is a household bill and vehicle document organizer intended for a general audience and is not directed to children under 13.

## 9. Changes and contact

Updates to this policy are published on this page with each app release. Questions or privacy issues can be reported at <https://github.com/vishnuprasad0/app-policies/issues>.
