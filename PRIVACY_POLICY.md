# Whizzle Privacy Policy

*Last updated: November 2026*

Whizzle is a math learning app for kids ages 6 to 12. We take your family's privacy seriously. Here is how we handle data, in plain language.

## What Data We Collect

When you use Whizzle, the app stores the following information on your device:

- **Profile information**: Names, avatar choices, and optional photos for each family member's profile.
- **Math scores**: Records of practice sessions, including which operations were attempted, how many were correct, the difficulty level, and when the session took place.
- **Progress tracking**: Summary stats showing how each child is doing in each math area over time.
- **Family setup**: The family name and the list of people who have joined the family. Family membership is by personal invitation from the family organizer (ADR-003 §Decision).
- **Parent PIN**: An encrypted numeric PIN that parents set to access settings and protect the parent gate. The PIN itself is never readable, only a scrambled hash is stored — and that hash never leaves the device that set it (see [How Data Is Stored](#how-data-is-stored)).
- **App preferences**: Settings like whether onboarding has been completed and which profile is currently active.

## What We Do NOT Collect

- We never ask for a child's real name, email address, or any personal identifiers beyond a display name you choose.
- We do not track location.
- We do not access contacts, photos (unless you choose to add one to a profile), or any other data on your device.
- We do not show ads.
- We do not use analytics or tracking services of any kind.
- We do not collect browsing history, search history, or usage data.

## How Data Is Stored

All data is written to your device first, using Apple's built-in SwiftData storage. It never leaves your device unless you turn on iCloud sync.

If you turn on iCloud sync, your family's record, profiles, scores, and progress are synced using Apple's CloudKit service. For a family that spans more than one Apple ID, that data lives in the **family organizer's iCloud container** — the organizer is the person whose device created the family (ADR-003 §Decision). It is visible only to the family participants the organizer invited and who accepted, and to no one else, including us.

Two things deliberately do not travel that way:

- **Per-device settings** (app preferences such as whether onboarding is complete, and which profile is active) stay on the device that set them.
- **Parent PIN material** — the scrambled PIN hash (`pinHash`) and the stored PIN length (`pinLength`) — never leaves the device that set it. It is excluded from shared sync, so no other family participant's device ever receives it (ADR-003 §Implementation → Entity split).

Shared family data is stored in the organizer's iCloud account, so it counts against the **organizer's** iCloud storage, alongside the organizer's other iCloud data (ADR-003 §Implementation → Quota & ops).

### Sharing a Family Across Apple IDs

A family can share scores across devices signed into **different Apple IDs**, not only the same one (ADR-003 §Decision).

- **Invitations are per person.** The organizer invites each participant individually — by email address, phone number, or share link — and each person accepts with their own Apple ID (ADR-003 §Decision).
- **Apple's iCloud Family Sharing group is not required.** Whizzle's family membership is separate from Apple's Family Sharing group: inviting someone works the same way whether or not you are in the same Apple Family (ADR-003 §Decision).
- **Every participant needs an Apple ID.** A device must be signed into iCloud with an Apple ID to accept an invitation and receive family data. **A child with no Apple ID cannot take part in a shared family.** Creating an Apple ID for a child — Apple's managed child-account setup, run by the parent — happens in iOS Settings through Apple, not inside Whizzle (ADR-003 §Decision).
- **Removing someone ends their access.** The organizer removes a participant from the family; that cuts the participant off from the shared data at the iCloud level, and the app's parent gate remains as a second layer of protection (ADR-003 §Implementation → Permissions).

## Why We Collect This Data

Every piece of data we store serves a purpose:

- **Math scores and progress**: So kids can see their improvement, parents can track learning, and the app can adjust difficulty appropriately.
- **Profiles and family setup**: So multiple children in a family can each have their own experience and progress.
- **Parent PIN**: To keep parental controls secure so only a grown-up can adjust settings or access family management.

## Children's Privacy (COPPA)

Whizzle is designed for children under 13. We comply with the Children's Online Privacy Protection Act (COPPA) as follows:

- **No personal information collected**: Children create profiles with a display name and emoji avatar of their choosing. No real name, email, or identifying information is required or collected.
- **Parental controls**: A Parent Gate (secured by PIN) protects all settings, family management, and profile changes. Children cannot access these areas without the parent PIN.
- **Data stays in your family's own iCloud**: Data is written to the device first. When iCloud sync is on, it is stored in iCloud — in the family organizer's container for a family that spans Apple IDs — and is visible only to the participants the organizer invited and who accepted (ADR-003 §Decision, §Implementation → Quota & ops). No data is sent to our servers, because we do not have any servers.
- **Apple ID required for shared families**: Taking part in a family that spans Apple IDs requires an Apple ID signed into iCloud on the child's device. A parent sets up a managed child Apple ID through Apple; Whizzle does not create accounts and never receives Apple ID credentials (ADR-003 §Decision).
- **No advertising or tracking**: There are no ads and no analytics in Whizzle.

If you have questions about our COPPA practices, please contact us at the email below.

## Third Parties

We do not share data with any company. Period.

The only people who can see a family's data are the family participants the organizer invited and who accepted the invitation (ADR-003 §Decision) — the same household members who would see the scores on a shared device. Apple stores that data as part of iCloud.

- No advertising networks
- No analytics providers
- No data brokers
- No third-party SDKs that collect data

If you turn on iCloud sync, your data is stored in iCloud per the terms of Apple's privacy policy (https://www.apple.com/privacy). We do not have access to it.

## In-App Purchases

Whizzle may offer in-app purchases for premium features. All purchases are processed by Apple through StoreKit. We do not collect, store, or see your payment information.

## Data Deletion

You are in control of your data at all times:

- **Delete a profile**: Remove any child's profile (and all their scores) from the Family Management screen. This deletes the data from your device.
- **Delete the family**: Remove the entire family, including all profiles and scores, from the Family Management screen.
- **Remove a participant**: The family organizer removes a participant, which cuts that person off from the shared family data (ADR-003 §Implementation → Permissions). Data already on the removed device stays there until that person deletes the app or the profile.
- **Delete the app**: Uninstalling Whizzle from your device removes all locally stored data. If iCloud sync was enabled, the data in your iCloud account can be deleted through your device's iCloud settings. For a shared family, the shared copy lives in the organizer's iCloud account (ADR-003 §Implementation → Quota & ops), so it is managed through the organizer's account rather than a participant's.

## Changes to This Policy

If we update this privacy policy, we will update the "Last updated" date at the top. Significant changes will be noted in the app's update description on the App Store.

## Contact Us

If you have questions about this privacy policy or how your data is handled, please contact us:

**Email**: support@captivedreamsconsulting.com

**Developer**: CaptiveDreams Consulting LLC
