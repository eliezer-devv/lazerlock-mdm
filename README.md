# LazerLock MDM — downloads &amp; setup

This public repository holds what phones and parents need to reach without a GitHub login — the signed release
APKs and two helper pages. **No app code lives here;** the code is in the private `lazerlock-mdm-private`
repository.

Download the latest **`lazerlock.apk`** from [Releases](../../releases/latest), then set up the phone over ADB
below. Once set up, the phone updates itself from this repo's releases — you never repeat this setup for future
versions.

## What LazerLock does

Everything is configured in the app behind the admin PIN:

- **Restrictions** — factory reset, safe boot, adding users, Wi-Fi/Bluetooth/hotspot, USB file transfer and more.
- **Website &amp; app filtering** — an always-on DNS-filtering VPN with category blocks and allow/block lists. Turning
  the VPN on also locks Private DNS automatically, so an encrypted custom DNS can't route around the filter.
- **Screen time** — daily limits, schedules (e.g. school hours, bedtime) and per-app limits; the child can ask for more.
- **Apps** — pause, pause &amp; hide, block installs/uninstalls; block an app's in-app browser or its "App info" page;
  **hide pictures** in Play Store, Spotify and Maps.
- **Calls &amp; messages** — block outgoing calls (LazerLock becomes the phone app only while this is on) and SMS.
- **Account/reset protection**, self-healing accessibility, and silent self-updates from this repo.

A **setup password** gates first-time setup, so a side-loaded copy can't be configured by someone who doesn't have it.

## Set up a phone

LazerLock becomes the phone's **Device Owner**, which manages the whole device. You do this once, over ADB.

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

Then open **LazerLock** on the phone and enter the **setup password** (ask the owner for it) — the phone can't be set
up without it. Then set an admin PIN, and **write down the recovery key** — it's the only way back in if you forget the
PIN without wiping the phone. If you don't have the setup password, the same screen has a button to release the phone
from LazerLock so it can be uninstalled.

### 3 — Grant the extra permissions

Android won't let a Device Owner grant these to itself, so grant them once over ADB. They survive updates and reboots.
(LazerLock's first-launch "Finish setup" step also deep-links any of these it can, so you can grant them on the phone
instead of over ADB — except WRITE_SECURE_SETTINGS, which is ADB-only.)

**Usage access** — for accurate screen-time counting:

```sh
adb shell appops set com.lazerlock.mdm GET_USAGE_STATS allow
```

(You can also do this by hand: Settings → Usage access → LazerLock.)

**Keep the accessibility service on** — needed for WhatsApp blocking, in-app-browser blocking and app time limits, and
lets LazerLock switch its accessibility service back on if it's turned off:

```sh
adb shell pm grant com.lazerlock.mdm android.permission.WRITE_SECURE_SETTINGS
```

**Unrestricted battery** — so Android doesn't put LazerLock to sleep and its protection keeps running:

```sh
adb shell dumpsys deviceidle whitelist +com.lazerlock.mdm
```

(Or by hand: Settings → Apps → LazerLock → Battery → Unrestricted. On first launch LazerLock also offers a shortcut to
this and to any other permission ADB didn't grant.)

### Done

LazerLock now manages the phone. Everything else — restrictions, schedules, time limits, website and app filtering —
is configured inside the app, behind the admin PIN. Future versions install themselves automatically from this repo's
releases.

## Forgot the admin PIN?

Open the **[unlock page](https://eliezer-devv.github.io/lazerlock-mdm/unlock/)** on any phone or computer, type your
recovery key and the number the phone shows, and type the code it gives back on the phone. Everything is worked out in
your browser; nothing is sent or saved, and it's useless without your recovery key.

## Reset-protection account ID

To find a Google account's numeric ID (used for reset protection in the app), open the
**[account-ID page](https://eliezer-devv.github.io/lazerlock-mdm/google-id/)** and sign in with that account on your
own device. It shows the account's email and ID; nothing is saved or sent anywhere else, and no account is added to
any phone.

## What's in this repo

- **Releases** — the signed LazerLock APKs. Managed phones check this repository's releases to update themselves
  (stable releases for everyone, pre-releases only for phones on the Test builds channel).
- **`unlock/`** — the forgotten-PIN unlock page (above), served by GitHub Pages.
- **`google-id/`** — the Google account-ID lookup (above), served by GitHub Pages.

Files here are published from the private repository (this README from `public/README.md`, the pages from
`tools/unlock.html` and `tools/google-id.html`); change them there, not here.
