---
layout: default
title: ChatEntry Privacy Policy
---


**Last updated: 1 August 2026**

ChatEntry ("the app") is published by Satish Soni. This policy explains what the
app does and does not collect. Contact: sksonip@gmail.com

## The short version

The phone numbers and messages you type never leave your device. The app has no
account, no server of its own, and no access to your contacts. It collects
anonymous usage statistics through Google Analytics for Firebase so the
developer can see how many people use the app and from which countries.

## What ChatEntry does with the number and message you type

ChatEntry turns your input into a standard WhatsApp link of the form
`https://wa.me/<number>?text=<message>` and hands that link to another app on
your device — WhatsApp, or whichever app you pick from the share sheet.

- The number and message are held in memory while the app is open, and are
  saved only to Android's own temporary instance state so your input survives a
  screen rotation. They are not written to any database or file.
- They are **never transmitted to the developer** and are never included in
  analytics.
- Once you tap **Open in WhatsApp** or **Share link**, the link is handled by
  the app you chose. What happens then is governed by that app's privacy policy,
  not this one.

## What ChatEntry does not access

- **Contacts.** The app requests no contacts permission and cannot read your
  address book. Not needing to save a contact is the entire point of the app.
- **Call logs, SMS, microphone, camera, files, or precise location.** None of
  these are requested.

## Analytics

ChatEntry uses Google Analytics for Firebase, provided by Google. It collects:

- **App interactions** — that the app was opened, and that a link was opened or
  shared, tagged with the two-letter code of the country you selected in the
  picker. No phone number or message text is attached to these events.
- **Device and diagnostic information** — device model, operating system
  version, app version, and crash-related diagnostics.
- **Identifiers** — a Firebase-generated app instance ID and the Android
  advertising ID, used to count distinct installs and attribute them.
- **Install referrer** — the Google Play referrer string for your install, used
  to see where installs come from.
- **Approximate location** — country or region, derived by Google from the IP
  address of the connection. Not GPS, and not more precise than region level.

This data is used only to understand app usage and stability in aggregate. It is
not sold, and it is not shared with third parties for advertising. ChatEntry
shows no ads.

Data collected by Firebase is processed under
[Google's Privacy Policy](https://policies.google.com/privacy) and is retained
according to Firebase's default retention settings.

## Opting out of analytics

You can reset or delete the advertising identifier used for attribution from
**Settings → Privacy → Ads** on most Android devices. Uninstalling the app stops
all further collection. To request deletion of previously collected analytics
data, email sksonip@gmail.com with your device model and approximate dates of
use, and the developer will submit a deletion request to Firebase.

## Children

ChatEntry is not directed at children under 13 and does not knowingly collect
data from them.

## Permissions

ChatEntry declares no permissions of its own. The Firebase Analytics library
adds `INTERNET`, `ACCESS_NETWORK_STATE`, `WAKE_LOCK`,
`ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION`,
`com.google.android.gms.permission.AD_ID`, and
`BIND_GET_INSTALL_REFERRER_SERVICE`. All of them serve the analytics and
install-attribution described above; none grant access to your contacts,
messages, calls, files, or precise location.

## Changes

Material changes to this policy will be published here with an updated date, and
the app update that accompanies them will note the change.

## Trademark notice

ChatEntry is not affiliated with, endorsed by, or sponsored by WhatsApp Inc. or
Meta Platforms, Inc. WhatsApp is a trademark of Meta Platforms, Inc.
