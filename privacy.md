---
layout: default
title: Privacy Policy
---

# Privacy Policy

**Last updated:** December 4, 2026

## Introduction

Welcome to Bloomly ("Bloomly," "we," "our," or "us"). This Privacy Policy explains how we handle your information when you use our **"Budget Planner - Bloomly"** application (the "App"), available on **iOS (Apple App Store)** and **Android (Google Play)**.

We follow a privacy-first approach: **your financial data stays on your device and in your own personal cloud account - never on our servers.**

Bloomly is developed by SteviCraft Studio, an independent developer based in Germany.

> **Important - platform differences:** This policy covers both the iOS and the Android version. Most of it applies to both. Where the platforms behave differently (cloud storage, purchases, biometrics, widgets, notifications), the text is **explicitly split into an "iOS (Apple)" part and an "Android (Google)" part.** Please read the part that matches the device you use.

## Information We Do NOT Collect

On **both iOS and Android**, Bloomly does **NOT** collect, store, or transmit:

- ❌ Your transactions, income, or expense data
- ❌ Your savings goals, budgets, or debt information
- ❌ Your account names or balances
- ❌ Your personal name (if entered in app settings)
- ❌ Your email address
- ❌ Your phone number
- ❌ Your contacts
- ❌ Your photos or files
- ❌ Your location
- ❌ Your browsing history
- ❌ Device identifiers for advertising purposes

**We have no servers. We have no database. We never see your financial information.**

## How Your Data Is Stored

### On Your Device (both platforms)

Your transactions, categories, savings goals, debts, and preferences are stored **locally on your device**:

- **iOS (Apple):** using Apple's **SwiftData** framework.
- **Android (Google):** using the **Room / SQLite** database (`bloomly.db`) in the app's private sandbox.

On both platforms, this data never leaves your device except through the cloud backup described below (which goes to **your own** cloud account, not ours) or when you explicitly export it yourself.

### Cloud Backup - this is where iOS and Android differ

#### iOS (Apple) - iCloud / CloudKit

If you have iCloud enabled and are signed in, your data is **end-to-end encrypted** by Apple and synced across your Apple devices via Apple's CloudKit service - the same technology Apple uses for iCloud Photos and iCloud Drive.

This data lives in **YOUR** iCloud account, not ours. We have no access to it. Apple is the data processor; you are the data controller.

To manage it: **iPhone Settings → Apple ID → iCloud → Apps Using iCloud → Bloomly**.

#### Android (Google) - Android Auto Backup

On Android, the operating system's **Android Auto Backup** feature is enabled for Bloomly. This means Android may **automatically back up the app's data (your `bloomly.db` database, up to 25 MB) to YOUR personal Google Drive**, tied to your Google account.

Key facts about this backup:

- It is performed by **Android / Google at the operating-system level**, not by Bloomly.
- The backup is stored in **YOUR own Google Drive**, associated with your Google account.
- It is **encrypted**. On Android 9 and later, the backup is encrypted with a key derived from your device's PIN, pattern, or password, which **Google cannot access**.
- **We (SteviCraft Studio) have no access to this backup** and never receive its contents. Google acts as the data processor; you remain the data controller.
- The backup's main purpose is to restore your data when you reinstall the app or set up a new Android device.

**How to disable the Android backup** (if you prefer your data to stay only on the device):

- Android system: **Settings → Google → Backup** (or **Settings → System → Backup**), and turn off backup for Bloomly / for the device.

> Note: This is the Android equivalent of iCloud on iOS. In both cases the backup lives in **your** personal cloud account, encrypted, and we never see it.

## Home Screen Widgets - iOS (Apple) only

The Home Screen widgets (Small, Medium, Large) are available **only in the iOS version**. The Android version currently does **not** include Home Screen widgets.

On iOS, the widget functionality:

- Reads data **only** from the App Group container shared between the app and the widget extension
- Keeps all data on your device - widgets do not transmit any information
- Stores widget snapshots as local JSON files in your device's protected sandbox
- Uses a custom URL scheme (`bloomly://`) to open the main app

**Widgets do not transmit any data, access the network, or send analytics.**

## In-App Purchases - iOS and Android handled differently

Bloomly offers a one-time **Pro** purchase. Payment and purchase verification work differently on each platform.

#### iOS (Apple)

- Apple handles the payment through your existing Apple ID. Apple is the merchant of record.
- We use **RevenueCat** to verify the purchase/entitlement. RevenueCat receives only:
  - an **anonymous user ID** (a random string, not linked to your identity),
  - your **purchase status** (e.g. "Pro: active"),
  - the **product purchased**, and
  - your **country** (anonymized, for tax purposes).
- RevenueCat does **not** receive your name, email, or any financial data.
- Apple's Privacy Policy: https://www.apple.com/legal/privacy/
- RevenueCat's Privacy Policy: https://www.revenuecat.com/privacy

#### Android (Google)

- The Android version uses **Google Play Billing directly** (`com.android.billingclient`). **RevenueCat is NOT used on Android.**
- **Google is the merchant of record** and processes the payment through your Google account.
- Your Pro status (for the product `bloomly_pro_lifetime`) is verified against Google Play and then cached **locally on your device**. We do not operate any server in this process and never receive your payment details.
- Google's handling of your purchase is governed by Google's Privacy Policy: https://policies.google.com/privacy

On **both platforms**, no payment information (card numbers, bank details, billing addresses) ever passes through Bloomly or its developer.

## Analytics and Tracking

On **both iOS and Android**, Bloomly contains **NO analytics tracking**:

- ❌ No Google Analytics
- ❌ No Facebook SDK
- ❌ No Mixpanel / Amplitude
- ❌ No third-party advertising trackers
- ❌ No device fingerprinting
- ❌ No App Tracking Transparency (ATT) prompts needed (iOS)

The app does not connect to any analytics service. We do not know how many users we have, which features they use, or how long they spend in the app.

## Notifications - iOS (Apple) only

Local notifications (daily expense reminders, goal milestone celebrations, recurring transaction reminders) are currently available **only in the iOS version**. The Android version does **not** currently send notifications.

On iOS, **all notifications are 100% local** and handled by Apple's UserNotifications framework on your device. No data is transmitted to any server, and we do not use any remote push service (APNs).

You can disable them on iOS: in-app **Profile → Notifications**, or **iOS Settings → Notifications → Bloomly**.

## Biometric Lock

Bloomly offers an optional biometric app lock. The biometric check is always handled by the operating system; the App only receives a success/failure signal and never the biometric data itself.

- **iOS (Apple):** Face ID / Touch ID, handled by Apple's Secure Enclave.
- **Android (Google):** fingerprint / face unlock via Android's **BiometricPrompt**, handled by the Android system.

On both platforms you can enable/disable it in **Profile → Biometric Lock**.

## Data We Do Not Share

Because we do not collect your data, we cannot:

- Sell it to advertisers
- Share it with marketing companies
- Provide it to analytics platforms
- Disclose it to data brokers

**No third party will ever see your transactions, balances, or financial situation through Bloomly.**

## Children's Privacy

Bloomly is not directed at children. The app is designed for adults managing personal finances, and we do not knowingly collect any information from anyone, including children.

## Your Rights (GDPR, CCPA, and Beyond)

Because we don't collect your data, **most data privacy rights don't directly apply to us** - there's no data to access, delete, or transfer from our systems. However:

- **Right to Access:** All your data is visible to you directly in the app at any time.
- **Right to Delete:** Delete the app from your device to remove local data. To remove the cloud copy, also disable iCloud sync (iOS) or delete/turn off the Android backup in your Google account (Android).
- **Right to Portability:** Use the **"Export to CSV"** feature to download all your transactions as a standard CSV file (Pro feature). Available on both platforms.
- **Right to Withdraw Consent:** Disable iCloud sync (iOS) or Android Auto Backup (Android) at any time.

For data stored in **your** iCloud (iOS) or **your** Google Drive (Android), Apple or Google respectively is the data controller for that storage - contact them directly for cloud-specific requests.

### Special Note for EU Users (GDPR)

As an EU-based developer (Germany), we comply with the GDPR. Because Bloomly is designed as a zero-data-collection app:

- **No personal data is processed** by Bloomly or its developer on our own systems.
- **Data Protection Officer (DPO):** Not applicable (we process no personal data ourselves).
- Any cloud backup (iCloud on iOS, Google Drive on Android) resides in **your own** account; Apple or Google acts as processor for that storage, not us.

If you have GDPR-related questions, you may contact us at the email below.

## Data Retention

Your data is retained for as long as you keep the app installed and your cloud backup active:

- **iOS (Apple):** data remains in your iCloud while sync is enabled. Disabling sync and deleting the app removes it (per Apple's standard deletion process).
- **Android (Google):** data remains in your Google Drive while Android Auto Backup is enabled. Turning off backup / deleting the backup in your Google account and uninstalling the app removes it.

## International Users

Bloomly is available worldwide. Regardless of where you are located, your data stays in your own cloud account (Apple's or Google's data-residency policies apply). We do not transfer your data internationally because we never possess it. This Privacy Policy applies to all users globally.

## App Store / Google Play

Both the Apple App Store and Google Play have their own privacy practices and collect information about your download and purchase that we do not have access to.

- Apple: https://www.apple.com/legal/privacy/
- Google Play: https://policies.google.com/privacy

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. When we do, the "Last updated" date at the top will change, and significant changes will be announced in the app's release notes.

## Contact Us

Questions about this Privacy Policy or Bloomly's privacy practices?

**Email:** support@stevicraft.com

**Developer:** SteviCraft Studio
**Location:** Germany

We typically respond within 2-3 business days.

## Privacy Summary (TL;DR)

> **We don't have your data. We don't want it.** On iOS your data lives in **your** iCloud; on Android it is backed up to **your** Google Drive - both encrypted, both in your own account. We see nothing. 🌸

That's the Bloomly promise.

---

*Bloomly - Where your money blooms ❀*
*A privacy-first budget tracker by an independent developer*
*Made with ❤️ in Germany*
