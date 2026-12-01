# HR+ iOS 27 patch

An experimental iOS 27 compatibility patch for **two specific HR+ firmware profiles (V007 and V004)**, with an Android installer and a separate firmware download.

Initial pairing and music playback in both earbuds were reported working on **one V007 pair and one V004 pair, each with an iPhone 17 running iOS 27.0**. This is an unofficial community modification, not an Apple, HR or BullSuper release.

## Downloads

Choose **one** option. The APK already includes the firmware; you do not need both downloads.

| Option | Download | What it contains |
|---|---|---|
| Android installer — recommended | [HRplus-iOS27-V004-V007-English.apk](apk/HRplus-iOS27-V004-V007-English.apk?raw=true) | The modified BullSuper-based app, English update controls and both patched firmware files. Accepts the V007 and V004 profiles. |
| Original V007-only installer | [HRplus-iOS27-English.apk](apk/HRplus-iOS27-English.apk?raw=true) | The v0.1.0 installer. Accepts only the V007 profile. |
| Firmware only — advanced users | [HRplus-V007-iOS27-firmware-v1.zip](firmware/HRplus-V007-iOS27-firmware-v1.zip?raw=true) | Left/right FOTA `.bin` files, instructions and SHA-256 checksums. No app. |

Download the APK using GitHub's **Download raw file** button if your browser opens its file page. File fingerprints are in [SHA256SUMS.txt](SHA256SUMS.txt).

## Exact compatibility

The tested devices report one of:

```text
A5G_BY_G23_M05_ST_007_20260122_L
A5G_BY_G23_M05_ST_004_20250625_L
```

**V004 earbuds are upgraded to the patched V007 firmware.** The vendor's update server offers the same V007 build to the whole `A5G_BY_G23_M05_ST` family, and that vendor file is exactly the input this patch was made from. See [docs/V004.md](docs/V004.md).

The V007 unit was sold as an AirPods Pro 2 V5.3 HR+ replica with an Airoha AB1562AE chip. **The chip name, sales name or a short “V7” label is not enough to establish compatibility.** Other boards, firmware profiles and revisions have not been validated. This is not a TigerBuilder firmware conversion.

The installer checks the full profile received from the connected device before enabling the update. If verification fails, stop; do not bypass the check or rename a firmware file to force acceptance.

## Install using Android

1. Download and install **HRplus-iOS27-V004-V007-English.apk** on an Android phone or tablet. Allow installation from that source if Android asks. The installed app is called **HR+ iOS27 Test** and is separate from official BullSuper. If the v0.1.0 app is already installed, uninstall it first; the two APKs are signed with different keys.
2. Close BullSuper, FlyCC and other earbud apps. Disconnect the earbuds from other devices, pair them in Android Bluetooth settings, then open the app and select them using **+** on **My earbuds**.
3. Keep **both earbuds outside the charging case**, with **more than 20% battery each**, near the Android device.
4. Open **Update → Earbud firmware → Verify patch**. This checks the connected profile and bundled files; it does **not** flash firmware.
5. When verification succeeds, select **Install patch**, read the confirmation and confirm. **Cancel** closes the dialog without starting an update.
6. Keep the app open and the earbuds out of the case until the update **and restart** finish. Reaching 100% transfer is not the final success state. Do not start a second update while waiting for restart.
7. After success, disconnect from Android and test pairing and music on the iPhone.

**Flashing is experimental and can make an incompatible device unusable; recovery is not guaranteed.** The app uses the existing Airoha transfer flow and retains its battery/integrity checks, but these checks do not guarantee compatibility with every unit.

## What changed?

The firmware modification changes **18 bytes within a 37-byte validation block**. When the expected value of one negotiation byte is zero, it additionally accepts `0x80`. The command check, another parameter check and all nonzero configured expectations remain strict.

The firmware version stays **V7 / V007**. That is intentional: do not reflash just because the version number has not changed. A later official firmware installation may overwrite this modification; its compatibility has not been tested.

The app provides the bundled patch, checks the exact profile and file hashes, and adds English, readable update controls. Its original Airoha transfer implementation is retained.

- [Technical patch explanation](docs/PATCH.md)
- [V004 support](docs/V004.md)
- [What was tested](docs/VALIDATION.md)
- [Firmware-only instructions and individual files](firmware/README.md)
- [Credits and third-party components](CREDITS.md)

## Scope of validation

Validation for V007 is limited to the initial iPhone 17 / iOS 27.0 pairing and music test on one pair. For V004, one pair was flashed with the V004/V007 APK. Its owner reported installer success, pairing, music in both earbuds, and working calls, microphone and ANC on iPhone 17 / iOS 27.0. Repeated reconnections, battery life, other devices and other OS versions were not individually validated. No universal compatibility or seamless switching claim is made.

The v0.1.0 English APK was installed and its navigation, file verification and confirmation/cancel controls were checked. Its firmware and transfer checks match the earlier successful flashing build; the v0.1.0 English APK was **not used for an additional flash test**. The V004/V007 APK was used for the V004 flash.

## Reporting results

Include the full firmware profile, phone model, iOS version, Android version, and the exact stage/error shown by the installer. Do not post private pairing keys or unredacted diagnostic logs.
