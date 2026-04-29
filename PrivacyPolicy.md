# Privacy Policy

**Last updated: April 29, 2026**

This Privacy Policy describes how Imagic ("the App", "we", "us") handles information when you use the App. Imagic is developed and operated by Boris Spiro ("the Developer").

## Summary

Imagic is designed to work entirely on your device. We do not run servers, we do not have user accounts, and we do not collect, store, or transmit personal information. Image conversion happens locally on your iPhone or iPad — your photos never leave the device through us.

## Information We Do Not Collect

- We do not collect personally identifiable information (name, email, phone number, address).
- We do not collect or transmit your photos, images, files, conversion history, or any content you process with the App.
- We do not use analytics SDKs, advertising SDKs, or third-party trackers.
- We do not fingerprint your device.
- We do not sell, rent, or share data with third parties.

## Information Processed Locally on Your Device

Some information is created and stored only on your device. It is never sent to us:

- **Conversion history**: when you convert images, the App saves a small record (timestamps, source format, target format, file sizes, and a thumbnail) using Apple's SwiftData framework. This data lives in the App's local sandbox on your device. You can delete it at any time from the History screen, and it is removed automatically when you uninstall the App.
- **Preferences**: your selected target format, quality slider position, onboarding completion flag, and appearance choice are stored using `UserDefaults`. They never leave the device.
- **Temporary files**: converted images are written to the App's temporary directory so you can share or save them. The App removes these files automatically.

## Photos and Files Access

The App requests access to two types of system resources, and only when you actively initiate an action:

- **Photo Library**: accessed via Apple's `PhotosPicker` when you tap "Photos". The picker is operated entirely by iOS — Imagic only receives the specific images you select. We do not request full library access.
- **Save to Photos**: when you choose to save a converted image to your library, the App requests "Add Photos Only" permission (`NSPhotoLibraryAddUsageDescription`). We never read, scan, or copy other items from your library.
- **Files**: accessed via the system file importer/exporter when you tap "Files" or share a result. iOS hands us only the file you pick.

You may revoke any of these permissions at any time in iOS Settings → Privacy & Security → Photos / Files.

## Network Connections

The App makes one outbound network request, on launch, to Apple's public iTunes Search API (`itunes.apple.com`) to check whether a newer version of Imagic is available on the App Store. This request contains only the App's bundle identifier — no personal information is sent. If you would like to disable this check, you may launch the App in airplane mode; the rest of the App functions without network.

The App does not use any third-party network services.

## Subscriptions and Purchases

Imagic Pro subscriptions and the lifetime purchase are handled exclusively by Apple's StoreKit framework. We never see your Apple ID, payment method, billing address, or transaction details. Apple's privacy practices apply to the purchase flow; see https://www.apple.com/legal/privacy for details.

## Children's Privacy

Imagic is not directed at children under 13. We do not knowingly collect any information from children. The App is rated 4+ on the App Store and contains no ads, no in-app messaging, and no user-generated content visible to others.

## Data Retention and Deletion

Because we do not collect data, there is no remote data to retain or delete. Local data (history, preferences, temporary files) is removed when you delete the corresponding history entries, reset preferences in Settings, or uninstall the App.

## International Users

The App is available worldwide. Because we do not collect or transmit personal data, transfers across jurisdictions do not occur.

## Changes to This Policy

We may update this Privacy Policy from time to time. The "Last updated" date at the top reflects the current version. Material changes will be communicated via the App or its App Store listing.

## Contact

If you have questions about this Privacy Policy, contact:

**Boris Spiro** — spiroboris91@icloud.com
