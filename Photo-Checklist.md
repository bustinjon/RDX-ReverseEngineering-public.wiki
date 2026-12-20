# Photos and screenshots still needed

[Back to getting started](https://github.com/jefflikesbagels/hackura-docs/wiki/Home)

**Four images are ready to capture.** One more is on hold for the Windows guide. The IDs match the comments in the guide files. Gaps in the numbering are intentional.

Save each finished image at the suggested path below, starting from the root of **`hackura-docs.wiki`**. For example, `images/head-unit/dashboard-overview.jpg` goes in the wiki’s `images/head-unit/` folder.

## Ready to capture

| ID and guide | What to capture | Suggested path |
| --- | --- | --- |
| 01 · [Getting started](https://github.com/jefflikesbagels/hackura-docs/wiki/Home#before-you-go-to-the-car) | A wide photo showing the dashboard display and touchpad together. Include the vehicle’s model year and trim in the caption. | `images/head-unit/dashboard-overview.jpg` |
| 03 · [NixOS](https://github.com/jefflikesbagels/hackura-docs/wiki/Linux-Setup#nixos) | A terminal showing the active Nix shell prompt, the `adb version` command and its output. Crop out the username and hostname. | `images/linux/nixos-adb-version.png` |
| 08 · [USB authorization](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#connect-the-cable) | The car’s **Allow USB debugging?** prompt before approval. Keep the checkbox and buttons visible. Cover the entire key fingerprint. | `images/head-unit/allow-usb-debugging-prompt.png` |
| 09 · [Head unit details](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#3-read-the-head-unit-details) | One terminal screenshot showing all three commands and their results together. Keep the device code, Android release and **Physical size** readable. | `images/head-unit/adb-device-details.png` |

For **08**, the guide already shows the USB debugging **On** switch. The missing image is the separate prompt that asks whether to trust the laptop. If a direct capture isn’t possible, use a clear photo and change the extension to `.jpg`.

## On hold

| ID and guide | What to capture | Suggested path |
| --- | --- | --- |
| 02 · [Windows](https://github.com/jefflikesbagels/hackura-docs/wiki/Windows-Setup) | Once the instructions are ready, show the Platform-Tools folder with `adb.exe` and a PowerShell window showing `adb version`. | `images/windows/platform-tools-and-adb-version.png` |

## Optional additions

These would help illustrate newer steps. They don’t have numbered placeholders.

| Guide | What would help | Suggested path |
| --- | --- | --- |
| [Laptop connection](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#troubleshoot-the-laptop-connection) | A successful `adb devices` and `adb get-state` check. Hide the serial number while leaving the `device` status visible. | `images/head-unit/adb-connection-check.png` |
| [Restore phone projection](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#4-restore-phone-projection) | USB Mode Switch showing **CARPLAY** after switching back from ADB. | `images/head-unit/usb-mode-switch-carplay.png` |
| [Choose your main phone](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup#choose-your-main-phone) | The **Make main phone** choice before selecting a phone. The guide already shows the result. Hide the device ID. | `images/post-install/make-main-phone.png` |
| [Bluetooth troubleshooting](https://github.com/jefflikesbagels/hackura-docs/wiki/Bluetooth-Troubleshooting#2-forget-the-car-on-your-phone) | The Android phone’s **Forget** or **Unpair** confirmation. The car-side deletion screens are already covered. | `images/bluetooth/forget-car-on-android.png` |
| [Hackura settings](https://github.com/jefflikesbagels/hackura-docs/wiki/Hackura-Settings#main-screen) | Wireless Android Auto showing an active session. The guide already shows **ready** and **off**. | `images/settings/wireless-android-auto-connected.png` |

## Before publishing

- Take vehicle photos while parked. Keep unedited originals outside the wiki checkout.
- Remove location metadata and obscure personal details, including map locations, notifications, serial numbers, pairing codes and account names.
- Use lowercase filenames with hyphens. Save screenshots as PNG and camera photos as JPEG. Match the filename and extension exactly in the guide.
- For a numbered image, replace the matching comment in the guide with the image and descriptive alt text. For a shared image, reuse the same path wherever it appears.
- Check that the image loads on the published page, then remove its row from this checklist.

---

[← Previous · Wireless troubleshooting](https://github.com/jefflikesbagels/hackura-docs/wiki/Bluetooth-Troubleshooting) &nbsp; · &nbsp; [Next · Getting started →](https://github.com/jefflikesbagels/hackura-docs/wiki/Home)
