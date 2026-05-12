# MemoryX Privacy Policy

_Last updated: May 12, 2026

> **Before publishing this:** replace the bracketed placeholders below with your real values. Then host this file on a public URL — GitHub Pages is free and works well. The published URL goes into both the Apple App Store Connect and Google Play Console listings, and into the in-app "Privacy Policy" link.

This policy explains what information MemoryX collects, why, and what control you have over it.

## Who runs MemoryX

MemoryX is operated by:

- **Developer:** Jonathan Manuel
- **Contact email:** jonathan.jfm@gmail.com
- **Country of operation:** Thailand

If you have a question or want your data deleted, email the address above.

## What we collect

MemoryX collects only what's needed for the app to work. There are two cases:

**If you don't sign in.** Everything stays on your device. We don't see any of your data. No analytics, no telemetry, no advertising IDs. The app stores game progress (unlocked stages, best times, daily challenge results) in local app storage that you can wipe at any time by uninstalling the app or clearing app data in your device settings.

**If you sign in with Google or Apple.** We use the email address and display name from your account to identify you across devices. We additionally store the same game progress data described above in our backend (Google Firebase Firestore, region [YOUR REGION]) under your unique account ID, so it can sync between your devices. We do not collect contacts, photos, location, microphone, or any other phone data.

The list of fields stored against your account is:

- Firebase user ID (an opaque random string assigned by Firebase)
- Email address (from your Google or Apple account)
- Display name (from your Google or Apple account; Apple may return "anonymized" instead of your real name if you choose)
- Profile picture URL (Google only; not stored, only displayed)
- Game progress: which stages you've unlocked and cleared, your best level reached, your fastest times per level per stage, your daily challenge history, your streak counts

## Where it's stored

Your game progress, when synced, is stored in **Google Firebase Firestore** in the South East Asia region. Firebase is a service provided by Google LLC. Firebase's privacy and security practices are governed by Google's privacy policy at <https://policies.google.com/privacy>.

Authentication is handled by **Firebase Authentication** with **Sign in with Google** and **Sign in with Apple** as the providers. We do not see, store, or have access to your Google or Apple account password.

We do not transfer your data to any other third party.

## How long it's kept

Your data is retained for as long as your account exists. When you delete your account from inside the app (Profile screen → "Delete my account") or by emailing us, your Firestore document is removed within 24 hours and your Firebase Authentication record is deleted immediately.

If you uninstall the app without first deleting your account, your local data is removed but your cloud profile remains until you sign in again or request deletion. To delete your cloud profile after uninstalling, email us at [YOUR EMAIL] and we will remove it within 30 days.

## Children's privacy

MemoryX is suitable for general audiences and does not specifically target children under 13. We do not knowingly collect data from children under 13. If you believe a child under 13 has signed in, please email us and we will delete the account.

## Your rights

You can:

- **Access** the data we hold about you — email us and we'll export your Firestore document as JSON.
- **Delete** your account — use the in-app "Delete my account" button, or email us.
- **Withdraw consent** — sign out of the app. Cloud sync stops immediately. Your local data remains on your device.
- **Object** to processing — stop using the app, or email us to remove your data.

If you live in the EU, the UK, or California, additional rights apply under GDPR / UK GDPR / CCPA. Email us to exercise them.

## Changes to this policy

If we change this policy, we'll update the "Last updated" date at the top. Material changes will be announced in-app on the next launch after the update.

## Contact

jonathan.jfm@gmail.com
