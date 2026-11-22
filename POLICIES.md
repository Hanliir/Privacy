# Application privacy notices — review drafts

Last reviewed: November 22, 2026. **Drafts; not published or verified against every production build.**

These notices describe known application behavior from repository documentation. Confirm the shipped version, hosting, SDKs, diagnostics, and Apple App Privacy answers before publishing. The developer states that the apps do not intentionally collect user data for developer analytics or advertising. This does not mean that the apps make no network requests.

## Bruma (repository: Sova)

Bruma is a time-blocking application that interacts with the user's calendar. Calendar information is used to provide app functionality. **Verification required:** whether calendar entries are processed solely on-device; whether any information is synchronized through iCloud or other services; whether crash diagnostics or third-party SDKs transmit data. Do not publish a categorical no-data-transmission claim until verified.

## ManaBinder

ManaBinder stores card collections and deck data locally in the app's Application Support folder. It uses the device camera and on-device text recognition to identify cards, and it makes requests to Scryfall for card search, suggestions, and images. These requests may expose technical connection information to Scryfall. **Verification required:** whether scanned images or user collections are ever included in network requests, and any diagnostics or additional SDK behavior.

## RSSOS

RSSOS stores appearance preferences and feed-related information locally. It retrieves feeds, articles, and images from websites selected by the user, including background refresh when enabled. Those websites may receive ordinary request metadata such as IP addresses. RSSOS uses local notifications for feed alerts, according to its README. **Verification required:** embedded web content, additional SDKs, any cloud synchronization, and diagnostics.

## Other consumer applications

ManaStack, Three-Things-a-Day, and RambleForth require code-level review before their public privacy notices can be finalized. Their distribution status must also be confirmed.

## Scope

H2D Print Quoting is excluded from this consumer-app privacy-policy project because its developer identifies it as a private/internal app. This does not remove any privacy obligations associated with its business or customer data.

## Policy maintenance

Review privacy disclosures whenever app functionality changes. In particular, assess local storage, cloud synchronization, remote APIs, advertising, analytics, crash reporting, user accounts, and third-party integrations. Document what data is involved, its purpose, recipients, retention, and user controls as applicable. Check App Store Connect disclosures separately. Update the published policy and effective date only after verifying the deployed behavior.

Contact information and a public support link must be added before publishing app-specific notices.
