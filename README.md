# LazerLock MDM — downloads &amp; setup

This public repository holds what phones and parents need to reach without a GitHub login — the signed release
APKs and two helper pages. **No app code lives here;** the code is in the private `lazerlock-mdm-private`
repository.

Download the latest **`lazerlock.apk`** from [Releases](../../releases/latest), then set up the phone over ADB
below. Once set up, the phone updates itself from this repo's releases — you never repeat this setup for future
versions.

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

Then open **LazerLock** on the phone, set an admin PIN, and **write down the recovery key** — it's the only way back
in if you forget the PIN without wiping the phone.

### 3 — Grant the two extra permissions

Android won't let a Device Owner grant these to itself, so grant them once over ADB. Both survive updates and reboots.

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
