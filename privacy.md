---
layout: default
title: Privacy Policy
---

<div class="lang" lang="en" markdown="1">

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

</div>

<div class="lang" lang="de" markdown="1">

# Datenschutzerklärung

**Stand:** 4. Dezember 2026

## Einleitung

Willkommen bei Bloomly („Bloomly“, „wir“ oder „uns“). Diese Datenschutzerklärung erläutert, wie wir mit deinen Informationen umgehen, wenn du unsere App **„Budget Planner - Bloomly“** (die „App“) nutzt, erhältlich für **iOS (Apple App Store)** und **Android (Google Play)**.

Privatsphäre steht bei uns an erster Stelle: **Deine Finanzdaten bleiben auf deinem Gerät und in deinem eigenen persönlichen Cloud-Konto – niemals auf unseren Servern.**

Bloomly wird von SteviCraft Studio entwickelt, einem unabhängigen Entwickler mit Sitz in Deutschland.

> **Wichtig – Unterschiede zwischen den Plattformen:** Diese Erklärung gilt sowohl für die iOS- als auch für die Android-Version. Das meiste gilt für beide. Wo sich die Plattformen unterscheiden (Cloud-Speicher, Käufe, Biometrie, Widgets, Mitteilungen), ist der Text **ausdrücklich in einen Teil „iOS (Apple)“ und einen Teil „Android (Google)“ getrennt.** Bitte lies den Teil, der zu deinem Gerät passt.

## Daten, die wir NICHT erheben

**Sowohl unter iOS als auch unter Android** werden von Bloomly folgende Daten **NICHT** erhoben, gespeichert oder übermittelt:

- ❌ Deine Buchungen, Einnahmen oder Ausgaben
- ❌ Deine Sparziele, Budgets oder Angaben zu Schulden
- ❌ Deine Kontonamen oder Kontostände
- ❌ Dein Name (falls in den App-Einstellungen eingetragen)
- ❌ Deine E-Mail-Adresse
- ❌ Deine Telefonnummer
- ❌ Deine Kontakte
- ❌ Deine Fotos oder Dateien
- ❌ Dein Standort
- ❌ Dein Browserverlauf
- ❌ Gerätekennungen zu Werbezwecken

**Wir haben keine Server. Wir haben keine Datenbank. Wir sehen deine Finanzdaten nie.**

## Wie deine Daten gespeichert werden

### Auf deinem Gerät (beide Plattformen)

Deine Buchungen, Kategorien, Sparziele, Schulden und Einstellungen werden **lokal auf deinem Gerät** gespeichert:

- **iOS (Apple):** mit Apples Framework **SwiftData**.
- **Android (Google):** in der Datenbank **Room / SQLite** (`bloomly.db`) in der privaten Sandbox der App.

Auf beiden Plattformen verlassen diese Daten dein Gerät nur über die unten beschriebene Cloud-Sicherung (die in **dein eigenes** Cloud-Konto geht, nicht in unseres) oder wenn du sie selbst ausdrücklich exportierst.

### Cloud-Sicherung – hier unterscheiden sich iOS und Android

#### iOS (Apple) – iCloud / CloudKit

Wenn iCloud aktiviert ist und du angemeldet bist, werden deine Daten von Apple **Ende-zu-Ende verschlüsselt** und über Apples Dienst CloudKit zwischen deinen Apple-Geräten synchronisiert – dieselbe Technik, die Apple für iCloud-Fotos und iCloud Drive verwendet.

Diese Daten liegen in **DEINEM** iCloud-Konto, nicht in unserem. Wir haben keinen Zugriff darauf. Apple ist der Auftragsverarbeiter, du bist der Verantwortliche.

Verwalten kannst du sie unter: **iPhone-Einstellungen → Apple-ID → iCloud → Apps, die iCloud verwenden → Bloomly**.

#### Android (Google) – Android Auto Backup

Unter Android ist für Bloomly die Betriebssystemfunktion **Android Auto Backup** aktiviert. Das bedeutet, dass Android die **Daten der App (deine Datenbank `bloomly.db`, bis zu 25 MB) automatisch in DEINEM persönlichen Google Drive sichern** kann, verknüpft mit deinem Google-Konto.

Das Wichtigste zu dieser Sicherung:

- Sie wird von **Android / Google auf Betriebssystemebene** durchgeführt, nicht von Bloomly.
- Die Sicherung wird in **DEINEM eigenen Google Drive** gespeichert, zugeordnet zu deinem Google-Konto.
- Sie ist **verschlüsselt**. Ab Android 9 wird die Sicherung mit einem Schlüssel verschlüsselt, der aus PIN, Muster oder Passwort deines Geräts abgeleitet wird und auf den **Google nicht zugreifen kann**.
- **Wir (SteviCraft Studio) haben keinen Zugriff auf diese Sicherung** und erhalten ihre Inhalte nie. Google ist der Auftragsverarbeiter, du bleibst der Verantwortliche.
- Die Sicherung dient vor allem dazu, deine Daten wiederherzustellen, wenn du die App neu installierst oder ein neues Android-Gerät einrichtest.

**So deaktivierst du die Android-Sicherung** (wenn deine Daten nur auf dem Gerät bleiben sollen):

- Android-System: **Einstellungen → Google → Sicherung** (oder **Einstellungen → System → Sicherung**) und die Sicherung für Bloomly bzw. für das Gerät ausschalten.

> Hinweis: Das ist das Android-Gegenstück zu iCloud unter iOS. In beiden Fällen liegt die Sicherung verschlüsselt in **deinem** persönlichen Cloud-Konto, und wir sehen sie nie.

## Home-Bildschirm-Widgets – nur iOS (Apple)

Die Home-Bildschirm-Widgets (klein, mittel, groß) gibt es **nur in der iOS-Version**. Die Android-Version enthält derzeit **keine** Home-Bildschirm-Widgets.

Unter iOS gilt für die Widgets:

- Sie lesen Daten **ausschließlich** aus dem App-Group-Container, den sich App und Widget-Erweiterung teilen
- Alle Daten bleiben auf deinem Gerät – Widgets übermitteln keine Informationen
- Widget-Momentaufnahmen werden als lokale JSON-Dateien in der geschützten Sandbox deines Geräts gespeichert
- Zum Öffnen der Haupt-App wird ein eigenes URL-Schema (`bloomly://`) verwendet

**Widgets übermitteln keine Daten, greifen nicht auf das Netzwerk zu und senden keine Analysedaten.**

## In-App-Käufe – unterschiedlich unter iOS und Android

Bloomly bietet **Pro** als Einmalkauf an. Zahlung und Kaufprüfung funktionieren je nach Plattform unterschiedlich.

#### iOS (Apple)

- Apple wickelt die Zahlung über deine bestehende Apple-ID ab. Apple ist der Verkäufer (Merchant of Record).
- Wir nutzen **RevenueCat**, um den Kauf bzw. die Berechtigung zu prüfen. RevenueCat erhält ausschließlich:
  - eine **anonyme Nutzer-ID** (eine zufällige Zeichenfolge ohne Bezug zu deiner Identität),
  - deinen **Kaufstatus** (z. B. „Pro: aktiv“),
  - das **gekaufte Produkt** und
  - dein **Land** (anonymisiert, für steuerliche Zwecke).
- RevenueCat erhält **nicht** deinen Namen, deine E-Mail-Adresse oder Finanzdaten.
- Datenschutzerklärung von Apple: https://www.apple.com/legal/privacy/
- Datenschutzerklärung von RevenueCat: https://www.revenuecat.com/privacy

#### Android (Google)

- Die Android-Version nutzt **direkt Google Play Billing** (`com.android.billingclient`). **RevenueCat wird unter Android NICHT verwendet.**
- **Google ist der Verkäufer** (Merchant of Record) und wickelt die Zahlung über dein Google-Konto ab.
- Dein Pro-Status (für das Produkt `bloomly_pro_lifetime`) wird bei Google Play geprüft und anschließend **lokal auf deinem Gerät** zwischengespeichert. Wir betreiben dafür keinen Server und erhalten deine Zahlungsdaten nie.
- Für die Verarbeitung deines Kaufs durch Google gilt die Datenschutzerklärung von Google: https://policies.google.com/privacy

Auf **beiden Plattformen** laufen keinerlei Zahlungsdaten (Kartennummern, Bankverbindungen, Rechnungsadressen) über Bloomly oder den Entwickler.

## Analyse und Tracking

**Sowohl unter iOS als auch unter Android** enthält Bloomly **KEIN Analyse-Tracking**:

- ❌ Kein Google Analytics
- ❌ Kein Facebook SDK
- ❌ Kein Mixpanel / Amplitude
- ❌ Keine Werbe-Tracker von Drittanbietern
- ❌ Kein Geräte-Fingerprinting
- ❌ Keine Abfragen zur App-Tracking-Transparenz (ATT) nötig (iOS)

Die App verbindet sich mit keinem Analysedienst. Wir wissen nicht, wie viele Nutzer wir haben, welche Funktionen sie verwenden oder wie lange sie in der App sind.

## Mitteilungen – nur iOS (Apple)

Lokale Mitteilungen (tägliche Erinnerungen an Ausgaben, Meldungen zu erreichten Zielen, Erinnerungen an wiederkehrende Buchungen) gibt es derzeit **nur in der iOS-Version**. Die Android-Version verschickt momentan **keine** Mitteilungen.

Unter iOS sind **alle Mitteilungen zu 100 % lokal** und werden von Apples Framework UserNotifications auf deinem Gerät verarbeitet. Es werden keine Daten an einen Server übermittelt, und wir nutzen keinen Push-Dienst (APNs).

Deaktivieren kannst du sie unter iOS in der App unter **Profil → Mitteilungen** oder unter **iOS-Einstellungen → Mitteilungen → Bloomly**.

## Biometrische Sperre

Bloomly bietet optional eine biometrische App-Sperre. Die biometrische Prüfung übernimmt immer das Betriebssystem; die App erhält nur die Information, ob sie erfolgreich war, niemals die biometrischen Daten selbst.

- **iOS (Apple):** Face ID / Touch ID, verarbeitet von Apples Secure Enclave.
- **Android (Google):** Entsperren per Fingerabdruck oder Gesicht über Androids **BiometricPrompt**, verarbeitet vom Android-System.

Auf beiden Plattformen kannst du die Sperre unter **Profil → Biometrische Sperre** ein- oder ausschalten.

## Daten, die wir nicht weitergeben

Da wir deine Daten nicht erheben, können wir sie auch nicht:

- an Werbetreibende verkaufen
- an Marketingunternehmen weitergeben
- an Analyseplattformen übermitteln
- gegenüber Datenhändlern offenlegen

**Kein Dritter wird über Bloomly jemals deine Buchungen, Kontostände oder finanzielle Lage sehen.**

## Datenschutz von Kindern

Bloomly richtet sich nicht an Kinder. Die App ist für Erwachsene gedacht, die ihre persönlichen Finanzen verwalten, und wir erheben wissentlich von niemandem Daten, auch nicht von Kindern.

## Deine Rechte (DSGVO, CCPA und weitere)

Da wir deine Daten nicht erheben, **betreffen uns die meisten Datenschutzrechte nicht unmittelbar** – in unseren Systemen gibt es keine Daten, die man einsehen, löschen oder übertragen könnte. Dennoch gilt:

- **Recht auf Auskunft:** Alle deine Daten sind für dich jederzeit direkt in der App sichtbar.
- **Recht auf Löschung:** Lösche die App von deinem Gerät, um die lokalen Daten zu entfernen. Um auch die Cloud-Kopie zu entfernen, deaktiviere zusätzlich die iCloud-Synchronisation (iOS) bzw. lösche oder deaktiviere die Android-Sicherung in deinem Google-Konto (Android).
- **Recht auf Datenübertragbarkeit:** Mit **„Als CSV exportieren“** lädst du alle deine Buchungen als gewöhnliche CSV-Datei herunter (Pro-Funktion). Auf beiden Plattformen verfügbar.
- **Recht auf Widerruf der Einwilligung:** Du kannst die iCloud-Synchronisation (iOS) oder Android Auto Backup (Android) jederzeit deaktivieren.

Für Daten in **deiner** iCloud (iOS) oder **deinem** Google Drive (Android) ist Apple bzw. Google für diese Speicherung datenschutzrechtlich zuständig – wende dich bei cloudbezogenen Anfragen direkt dorthin.

### Besonderer Hinweis für Nutzer in der EU (DSGVO)

Als Entwickler mit Sitz in der EU (Deutschland) halten wir die DSGVO ein. Da Bloomly als App ohne jede Datenerhebung konzipiert ist, gilt:

- Bloomly oder der Entwickler verarbeiten **keine personenbezogenen Daten** auf eigenen Systemen.
- **Datenschutzbeauftragter:** nicht erforderlich (wir verarbeiten selbst keine personenbezogenen Daten).
- Eine Cloud-Sicherung (iCloud unter iOS, Google Drive unter Android) liegt in **deinem eigenen** Konto; Apple bzw. Google ist dafür Auftragsverarbeiter, nicht wir.

Bei Fragen zur DSGVO erreichst du uns unter der unten genannten E-Mail-Adresse.

## Speicherdauer

Deine Daten bleiben erhalten, solange die App installiert und deine Cloud-Sicherung aktiv ist:

- **iOS (Apple):** Die Daten bleiben in deiner iCloud, solange die Synchronisation aktiviert ist. Wenn du die Synchronisation deaktivierst und die App löschst, werden sie entfernt (gemäß Apples üblichem Löschverfahren).
- **Android (Google):** Die Daten bleiben in deinem Google Drive, solange Android Auto Backup aktiviert ist. Sie werden entfernt, wenn du die Sicherung deaktivieren bzw. in deinem Google-Konto löschen und die App deinstallieren.

## Internationale Nutzer

Bloomly ist weltweit verfügbar. Unabhängig von deinem Standort bleiben deine Daten in deinem eigenen Cloud-Konto (es gelten die Regeln von Apple bzw. Google zum Speicherort). Wir übermitteln deine Daten nicht ins Ausland, weil wir sie nie besitzen. Diese Datenschutzerklärung gilt für alle Nutzer weltweit.

## App Store / Google Play

Apple App Store und Google Play haben eigene Datenschutzpraktiken und erheben Informationen zu deinem Download und Kauf, auf die wir keinen Zugriff haben.

- Apple: https://www.apple.com/legal/privacy/
- Google Play: https://policies.google.com/privacy

## Änderungen dieser Datenschutzerklärung

Wir können diese Datenschutzerklärung gelegentlich aktualisieren. In diesem Fall ändert sich das Datum oben, und wesentliche Änderungen werden in den Versionshinweisen der App angekündigt.

## Kontakt

Fragen zu dieser Datenschutzerklärung oder zum Datenschutz bei Bloomly?

**E-Mail:** support@stevicraft.com

**Entwickler:** SteviCraft Studio
**Standort:** Deutschland

Wir antworten in der Regel innerhalb von 2 bis 3 Werktagen.

## Kurz zusammengefasst

> **Wir haben deine Daten nicht. Wir wollen sie nicht.** Unter iOS liegen deine Daten in **deiner** iCloud, unter Android werden sie in **deinem** Google Drive gesichert – beides verschlüsselt, beides in deinem eigenen Konto. Wir sehen nichts. 🌸

Das ist das Bloomly-Versprechen.

---

*Bloomly – Wo dein Geld aufblüht ❀*
*Ein Budgetplaner mit Privatsphäre an erster Stelle, von einem unabhängigen Entwickler*
*Mit ❤️ in Deutschland gemacht*

</div>
