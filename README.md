# MemoryX Privacy Policy

_Last updated: May 12, 2026_

This policy explains what information MemoryX collects, why, and what control you have over it. It is written in plain language. If anything is unclear, email the address at the bottom and we'll explain it.

## Who runs MemoryX

MemoryX is operated by:

- **Developer:** Jonathan Manuel
- **Contact email:** jonathan.jfm@gmail.com
- **Country of operation:** Thailand

If you have a question or want your data deleted, email the address above.

## What we collect

MemoryX falls into three buckets of data collection: what stays on your device, what we store in the cloud when you sign in, and what we always collect to keep the app working. Each is described below.

### 1. On-device data (always)

When you play MemoryX — signed in or not — the app stores your game progress in your phone's local storage. This data never leaves your device unless you sign in (see section 2). It includes:

- Unlocked stages, cleared stages, and the highest level you've reached per stage
- Best round times in Speed Mode (per stage)
- Daily challenge history and streak counts
- Achievements you've unlocked
- App settings: sound mute, haptics on/off, theme (light/dark), game pace, auto-advance preference

You can wipe local data at any time by going to your device's Settings → Apps → MemoryX → Clear data, or by uninstalling the app.

### 2. Cloud-synced account data (only if you sign in)

If you sign in with your Google account, MemoryX uses your account to sync your game progress between your devices. We store the following in our backend (Google Firebase Firestore, region `asia-southeast1` — Singapore):

- Firebase user ID (an opaque random string assigned by Firebase Authentication)
- Email address (from your Google account)
- Display name (from your Google account; you can change this inside the app)
- Profile picture URL (from your Google account; we don't store the image, only the URL)
- All the game progress fields listed in section 1
- A flag noting that you've signed in at least once, used to grant the "Cloud Native" achievement

We do not collect contacts, photos, location, microphone, calendar, or any other phone data.

Apple Sign-In is planned for a future release but is not currently active in the app.

### 3. Analytics and diagnostics (always)

MemoryX uses **Google Firebase Analytics** to understand how the app is used so we can improve it. Analytics is active for every player, signed in or not. The data Firebase Analytics collects automatically includes:

- A randomly-generated Firebase Installation ID (not linked to your name or email unless you sign in)
- Device model, operating system, OS version, app version
- Approximate country (derived from IP address; the IP itself is not stored)
- Language and time zone
- Session start, app open, screen view, and other standard usage events
- Custom events MemoryX sends: game started, level cleared, stage cleared, champion reached, game over, daily played, challenge shared, challenge accepted, challenge beaten, onboarding completed, signed in, signed out, account deleted, progress reset, achievement unlocked

Firebase Analytics is governed by Google's privacy policy at <https://policies.google.com/privacy>. We do not use Analytics data for advertising, and MemoryX does not contain any third-party advertising SDK.

If you sign in, Analytics also receives your Firebase user ID so we can see cohort metrics (e.g. how many signed-in players cleared a stage this week). We do not see your email or name through Analytics.

## What's publicly visible

Two pieces of data become readable by other MemoryX players when you choose to use the corresponding features. You opt in by signing in and playing or sharing — there is no implicit publication.

- **Global leaderboards.** When you finish a Speed Mode, Daily Challenge, or Challenge Mode round while signed in, your display name, profile picture URL, best level, and best time for that stage are written to a public leaderboard collection. Other signed-in players can see these. If you don't want your real name shown, change your display name in the Profile screen before playing online rounds.
- **Challenge codes.** When you share a Speed Mode score as a challenge code while signed in, a public document is created containing your category, level, target time, and Firebase user ID (the user ID, not your email or name). Anyone with the code can read it and post their attempt.

If you never sign in, none of your data is ever published.

## Where data is stored

Cloud data is stored in **Google Firebase Firestore** in the `asia-southeast1` (Singapore) region. Firebase is operated by Google LLC and inherits Google's security and compliance posture (ISO 27001, SOC 1/2/3, PCI DSS, GDPR-aligned).

Authentication is handled by **Firebase Authentication**. We do not see, store, or have access to your Google account password — sign-in happens directly between your device and Google.

We do not transfer your data to any other third party.

## How long it's kept

Cloud data is retained for as long as your account exists. When you delete your account from inside the app (Profile screen → "Delete my account"), the following happens:

- Your Firestore profile document is deleted within seconds.
- Your Firebase Authentication record is deleted immediately.
- Your local on-device data is also wiped automatically so a fresh sign-in does not resurrect old progress.
- Your rows on global leaderboards are NOT automatically deleted. They remain visible until you email us to remove them or until you re-sign in and overwrite them.

If you uninstall the app without first deleting your account, your local data is removed but your cloud profile and leaderboard rows remain. To remove them after uninstalling, email us at jonathan.jfm@gmail.com and we will delete them within 30 days.

Firebase Analytics retains aggregated event data for the default retention period configured in Firebase (currently 14 months). After that, individual events are aggregated into anonymous summaries.

## Children's privacy

MemoryX is suitable for general audiences and does not specifically target children under 13. We do not knowingly collect data from children under 13. If you believe a child under 13 has signed in, please email us and we will delete the account.

The on-device-only mode (no sign-in) is appropriate for children of any age: nothing leaves the device.

## Your rights

You can:

- **Access** the data we hold about you — email us and we'll export your Firestore document as JSON within 30 days.
- **Delete** your account — use the in-app "Delete my account" button (Profile screen), or email us. Both methods remove your account-linked data; emailing us is also how you remove leaderboard rows.
- **Withdraw consent** — sign out of the app. Cloud sync stops immediately. Your local data remains on your device.
- **Object** to processing — stop using the app, or email us to remove your data.

If you live in the **European Union or the United Kingdom**, additional rights apply under GDPR / UK GDPR, including the right to data portability and the right to lodge a complaint with your local data protection authority.

If you live in **California**, the CCPA gives you the right to know what personal information is collected, to delete it, and to opt out of any "sale" of personal information. MemoryX does not sell personal information.

If you live in **Thailand**, the Personal Data Protection Act (PDPA, B.E. 2562) gives you equivalent rights of access, correction, and deletion.

To exercise any of these rights, email us at the address below.

## Changes to this policy

If we change this policy, we'll update the "Last updated" date at the top. Material changes (e.g. a new category of data being collected, a new third-party processor, a change in retention period) will be announced inside the app on the next launch after the update, so you have a chance to review before continuing to use MemoryX.

## Contact

For privacy questions, data export requests, or account deletion outside the app:

**jonathan.jfm@gmail.com**
