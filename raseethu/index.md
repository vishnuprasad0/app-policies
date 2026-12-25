---
layout: default
title: Raseethu Privacy Policy
---

# Privacy Policy — Raseethu (രസീത്)

**Effective date:** 2026-12-25  
**Package ID:** `com.appmavens.raseethu`  
**Contact:** <https://github.com/vishnuprasad0/app-policies/issues>  

Raseethu is an offline-first bill, warranty, and vehicle document vault for Indian households. Your receipts, warranties, vehicle papers, and photos belong to you and stay on your phone unless you explicitly connect your own Google account to mirror to your personal Google Sheet & Drive folder or export/share them yourself.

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
  - Sync state (only populated if you enable Google Drive & Google Sheets sync): an app-generated install identifier (`device_id`), the signed-in Google account email, Drive folder/index file IDs, the linked Google Spreadsheet ID/title/URL, and last sync timestamps.
- **Receipt and document photos:** Stored in the app's private documents directory under `images/`. Photos are re-encoded as JPEGs (capped at 2000px on the long edge), which strips original camera EXIF metadata such as GPS location.
- **App preferences (`SharedPreferences`):** Selected UI language (`ml` or `en`), light/dark theme mode, reminder lead days, onboarding/permission prompt flags, and the Wi-Fi-only photo upload preference.

## 3. On-device text recognition and scanning

- **On-device OCR (`google_mlkit_text_recognition`):** Latin-script text recognition runs locally on your device to pre-fill shop names, dates, totals, GSTINs, and invoice numbers. Recognised text stays on your phone.
- **Document scanning (`google_mlkit_document_scanner` on Android):** Runs through Google Play Services' on-device ML Kit Document Scanner API when you choose "Scan receipt" (or falls back to the system camera/gallery picker).

## 4. Device permissions and how they are used

Raseethu explains why a permission is needed before prompting the operating system:

- **Notifications (`POST_NOTIFICATIONS` on Android 13+ / iOS local notifications):** Used solely to remind you before a product warranty or vehicle/personal document expires.
- **Alarms & boot receiver (`SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`):** Used to deliver expiry reminders around 10:00 AM local time and re-schedule pending reminders after your phone restarts. Granting exact alarms is optional: if exact-alarm permission is not granted (default on Android 14+), Raseethu automatically falls back to Android's inexact alarm delivery so expiry reminders still schedule cleanly without requiring exact-alarm access.
- **Camera & Photo Library:** Used only when you actively choose to photograph, scan, crop, or select a receipt or document photo.
- **Network state & Internet access:** Used only when you explicitly sign in to your Google account for optional Google Sheets & Google Drive sync/restore. Saving bills and viewing your vault never wait for or require network access.

## 5. Optional Google Drive & Google Sheets sync

Google Sheets & Google Drive backup is completely optional and disabled until you explicitly sign in from **Settings**:

- **Minimal scope (`drive.file`):** Raseethu requests **only** the non-sensitive `https://www.googleapis.com/auth/drive.file` scope. Raseethu can access **only** the `Raseethu/` folder (`raseethu-index.json` and `images/`) and the `Raseethu` Google Sheet it created inside your own Google Drive — it cannot read, list, or modify any other files in your Drive.
- **Your own Google Sheet mirror:** When you sync, Raseethu maintains a spreadsheet named **Raseethu** in your Google Drive with four human-readable tabs: `Bills`, `Warranties`, `Documents`, and `Meta`, containing your structured bill/warranty/document records, timestamps, IDs, and Drive photo links. While signed in, local changes schedule a background mirror update after a brief pause (and sync on app resume once a Sheet link is established), or you can trigger **Sync now** or **Open Sheet** directly in Settings.
- **Restore preview & recovery:** Using **Restore from Sheet** reads your linked `Raseethu` spreadsheet via Google Sheets API v4 and shows a diff preview (added, changed, or removed rows and queued photo downloads) before modifying your phone's local SQLite vault. Confirming restore updates local records and queues missing receipt/document photos from `Raseethu/images/` on Drive.
- **Sign-in details:** Google Sign-In displays your Google account email in Settings so you know which account holds your Sheet and backup. Raseethu does not send your email to any third party.
- **Metered-network protection:** Photo uploads wait for an unmetered (Wi-Fi/Ethernet) connection by default; you can change this in Settings. Structured records still sync when online.
- **Sign out & revocation:** Signing out in Settings clears cached Google authorization on your device and unlinks the active session. You can also revoke Raseethu's access anytime in your Google Account security settings and delete the `Raseethu` folder and spreadsheet directly in Google Drive.

## 6. Exporting and sharing

When you export a vault archive (`.zip`), CSV summary, or JSON backup from Settings, or share a receipt from its detail screen, Raseethu prepares the file locally and hands it to your device's system share sheet. You choose where to save or send it.

## 7. Data retention and deletion

- Deleting a receipt or document inside Raseethu removes it from your active vault (with a brief Undo option). If Google sync is connected, deletions are propagated on the next sync.
- Uninstalling Raseethu removes the local SQLite database, stored photos, and preferences from your device.
- To delete cloud copies, delete the `Raseethu` spreadsheet and the `Raseethu` folder inside your Google Drive.

## 8. Children's privacy

Raseethu is a household bill and vehicle document organizer intended for a general audience and is not directed to children under 13.

## 9. Changes and contact

Updates to this policy are published on this page with each app release. Questions or privacy issues can be reported at <https://github.com/vishnuprasad0/app-policies/issues>.
