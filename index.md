# Privacy Policy — Tutor CMS

**Last updated:** 2026-12-12  
**Package / Bundle ID:** `com.nabil.tutorcms`  
**Contact:** See the developer support email listed on the Google Play Store listing.

## 1. 100% Offline-First, Zero-Backend Architecture

Tutor CMS is designed to operate without a developer-operated cloud backend. All student records, guardian phone numbers, class batches, attendance logs, invoices, payment records, and receipt preferences are stored locally on your device in an on-device SQLite database. The developer does not collect, transmit, store, or have access to your academy's records.

## 2. Information You Store on Your Device

You may enter and manage the following categories of data locally:

- **Academy / Tutor Profile:** Business name, instructor name, phone number, currency, locale, tax/registration number, payment instructions, and optional UPI ID.
- **Students & Minors:** Student names, notes, enrollment records, and attendance history. Tutor CMS is a management tool intended exclusively for adult tutors, coaches, and academy administrators — it is not directed at children.
- **Parents / Guardians:** Guardian names, relationships, and phone numbers (entered manually, imported from CSV, or selected one at a time via the OS contact picker without granting broad contacts-list permission).

## 3. How Device Data Is Used

- **Messaging (WhatsApp / SMS / Phone):** Guardian phone numbers are used solely on-device to construct `https://wa.me/`, `sms:`, or `tel:` intents when you explicitly tap a send or call button. Messages are sent through your own WhatsApp or SMS app.
- **PDF Receipts & Reports:** Receipts, statements, and CSV exports are generated locally on your device and shared only when you initiate the OS share sheet.
- **Local Notifications:** Overdue fee digests and class start reminders are scheduled locally on your device using Android/iOS OS notification APIs. No push server is used. On Android you may also allow "Alarms & reminders" so class reminders arrive on time; it is optional.
- **App Lock:** Optional biometric or device-PIN lock uses the OS biometric prompt (`USE_BIOMETRIC` / Face ID). Biometric data never leaves your device's secure enclave, and screen-capture protection (`FLAG_SECURE`) hides sensitive screens from recent-app previews when enabled.
- **Purchases & Entitlements:** Optional one-time Pro upgrades are processed by Google Play Billing (or Apple App Store). Purchase entitlement status is cached locally in OS secure storage (`EncryptedSharedPreferences` / Keychain) and verified directly with the store.

## 4. Backups & Optional Integrations

- **Manual Encrypted Backups:** Backups exported as `.tcms` files are compressed and encrypted on-device using Argon2id and AES-256-GCM with a passphrase you choose.
- **Automated Local Snapshots:** Rolling local snapshots are encrypted on-device with a device-bound key stored in OS secure storage.
- **Android Auto Backup:** If enabled on your device, Android OS may back up the local SQLite database file to your personal Google account (up to Android's 25 MB limit), excluding secure storage credentials and local snapshot keys.
- **Google Drive Backup & Sync (Optional, Pro Academy):** If you connect Google Drive, the app uploads encrypted `.tcms` backups to a "Tutor CMS Backups" folder in your own Drive, when you ask and, while automatic backup is on, when you open or leave the app. It uses the `drive.file` permission, so it can access only files it created, and reads your Google account email address to show which account is connected. The developer receives none of this. Use of information received from Google APIs adheres to the Google API Services User Data Policy, including the Limited Use requirements. Disconnecting or using Delete All Data does not delete files already in your Drive; you can delete them there.

## 5. Data Retention & Deletion

You retain full control over all data stored in Tutor CMS:

- You can delete individual records or permanently erase all student, batch, attendance, invoice, payment, and local snapshot data at any time via **Settings > Delete All Data**.
- Uninstalling the app removes all local database files and snapshots stored in app-private storage.
