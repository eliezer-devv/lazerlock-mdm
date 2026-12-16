# LazerLock MDM — downloads &amp; setup

This public repository holds what phones and parents need to reach without a GitHub login — the signed release
APKs and two helper pages. **No app code lives here;** the code is in the private `lazerlock-mdm-private`
repository.

**Easiest: set up online** at **[lazerlock-api.lazerlock.workers.dev/setup](https://lazerlock-api.lazerlock.workers.dev/setup)**.
Plug the phone into a computer, open that page in Chrome or Edge, and follow its steps: it installs the latest
LazerLock, makes it Device Owner and grants its permissions for you, even with accounts still on the phone (on many phones). Or download
the latest **`lazerlock.apk`** from [Releases](../../releases/latest) and set up the phone over ADB as below. Once set up, the phone updates itself from this repo's releases — you never repeat this setup for future
versions.

## What LazerLock does

Everything is configured in the app behind the admin PIN:

- **Restrictions** — factory reset, safe boot, adding users, Wi-Fi/Bluetooth/hotspot, USB file transfer and more.
- **Website &amp; app filtering** — an always-on DNS-filtering VPN with category blocks and allow/block lists. Turning
  the VPN on also locks Private DNS automatically, so an encrypted custom DNS can't route around the filter.
- **Screen time** — daily limits, schedules (e.g. school hours, bedtime) and per-app limits; the child can ask for more.
- **Apps** — pause, pause &amp; hide, block installs/uninstalls; block an app's in-app browser or its "App info" page;
  choose which websites each app (Gmail and browsers too) may open inside itself;
  **hide pictures** in Play Store, Spotify and Maps.
- **Calls &amp; messages** — block outgoing calls (LazerLock becomes the phone app only while this is on) and SMS.
- **Account/reset protection**, self-healing accessibility, and silent self-updates from this repo.

A **license key** is needed to set up a phone: it's checked once, online, during setup, and then belongs to that phone
until LazerLock is removed. [Privacy policy](https://lazerlock-api.lazerlock.workers.dev/privacy).

## Set up a phone

LazerLock becomes the phone's **Device Owner**, which manages the whole device. You do this once, over ADB — either
with the [online setup page](https://lazerlock-api.lazerlock.workers.dev/setup), which runs these same steps from
Chrome or Edge, or by hand as below.

### What you need

- The phone to manage. Device Owner can only be set on a phone with **no accounts**, so you'll remove its accounts
  (or factory-reset it) first.
- A computer with **`adb`** installed ([Android platform-tools](https://developer.android.com/tools/releases/platform-tools)).
- The latest **`lazerlock.apk`** from [Releases](../../releases/latest).

### 1 — Prepare the phone

1. **Remove all accounts.** Settings → Accounts → remove every Google and other account (or factory-reset a phone
   that's already in use — back it up first). Device Owner can't be set while any account is present.
2. **Turn on USB debugging.** Settings → About phone → tap **Build number** seven times, then
   Settings → System → Developer options → turn on **USB debugging**.
3. Connect the phone to the computer and accept the **Allow USB debugging** prompt.

### 2 — Install and set LazerLock as Device Owner

```sh
adb install lazerlock.apk
adb shell dpm set-device-owner com.lazerlock.mdm/.enforcement.AdminReceiver
```

If the second command fails with *"Not allowed to set the device owner because there are already some accounts on
the device"*, an account is still on the phone — remove all accounts and run it again.

Then connect the phone to the **internet** (Wi-Fi or mobile data), open **LazerLock**, and enter your **license key**,
your first and last name, and your email. The phone can't be set up without a key. Then set an admin PIN, and **write down the
recovery key** — it's the only way back in if you forget the PIN without wiping the phone. If you don't have a license
key, the same screen has a button to release the phone from LazerLock so it can be uninstalled.

A key works on one phone at a time. **Removing LazerLock while the phone is online** (Settings → Remove management)
frees the key so you can use it on another phone. A key isn't freed if the phone is factory reset, or if LazerLock
is removed without internet.

### 3 — Grant the extra permissions

Android won't let a Device Owner grant these to itself, so grant them once over ADB. They survive updates and reboots.
(LazerLock's first-launch "Finish setup" step also deep-links any of these it can, so you can grant them on the phone
instead of over ADB — except WRITE_SECURE_SETTINGS, which is ADB-only.)

**Usage access** — for accurate screen-time counting:

```sh
adb shell appops set com.lazerlock.mdm GET_USAGE_STATS allow
```

(You can also do this by hand: Settings → Usage access → LazerLock.)

**Let LazerLock manage its accessibility service** — LazerLock switches it on while a setting needs it (WhatsApp
blocking, in-app-browser blocking, app time limits and others), keeps it on, and switches it off when nothing does:

```sh
adb shell pm grant com.lazerlock.mdm android.permission.WRITE_SECURE_SETTINGS
```

**Unrestricted battery** — so Android doesn't put LazerLock to sleep and its protection keeps running:

```sh
adb shell dumpsys deviceidle whitelist +com.lazerlock.mdm
```

(Or by hand: Settings → Apps → LazerLock → Battery → Unrestricted. On first launch LazerLock also offers a shortcut to
this and to any other permission ADB didn't grant.)

**Background use and exact alarms** — so Android doesn't stop LazerLock for background use (Android 9+), and schedules
start on time (Android 12+; on older phones the second command says the operation is unknown, which is fine):

```sh
adb shell appops set com.lazerlock.mdm RUN_ANY_IN_BACKGROUND allow
adb shell appops set com.lazerlock.mdm SCHEDULE_EXACT_ALARM allow
```

**Switch on the accessibility service** — so the phone doesn't ask for it later (this replaces any other accessibility
services; a freshly set-up phone has none):

```sh
adb shell settings put secure enabled_accessibility_services com.lazerlock.mdm/com.lazerlock.mdm.accessibility.LazerLockAccessibilityService
adb shell settings put secure accessibility_enabled 1
```

(If you skip this, LazerLock switches it on by itself when a setting needs it, using the WRITE_SECURE_SETTINGS grant
above. If nothing needs it, LazerLock switches it off again.)

### Done

LazerLock now manages the phone. Everything else — restrictions, schedules, time limits, website and app filtering —
is configured inside the app, behind the admin PIN. Future versions install themselves automatically from this repo's
releases.

## Forgot the admin PIN?

Open the **[unlock page](https://lazerlock-api.lazerlock.workers.dev/unlock)** on any phone or computer, type your
recovery key and the number the phone shows, and type the code it gives back on the phone. Everything is worked out in
your browser; nothing is sent or saved, and it's useless without your recovery key.

## Reset-protection account ID

To find a Google account's numeric ID (used for reset protection in the app), open the
**[account-ID page](https://lazerlock-api.lazerlock.workers.dev/google-id)** and sign in with that account on your
own device. It shows the account's email and ID; nothing is saved or sent anywhere else, and no account is added to
any phone.

## What's in this repo

- **Releases** — the signed LazerLock APKs. Managed phones check this repository's releases to update themselves
  (stable releases for everyone, pre-releases only for phones on the Test builds channel).

The unlock page and the Google account-ID page (above) are served by LazerLock's own server.

This README is published from the private repository (`public/README.md`); change it there, not here.
