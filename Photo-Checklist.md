# Photos and screenshots still needed

[Back to getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home)

**Four images are still needed.** Capture [one at your laptop](#at-your-laptop) and [three in the parked car](#in-the-parked-car). There are also [five optional screenshots](#optional-additions) and [one Windows screenshot on hold](#on-hold).

The wiki already uses all 42 screenshots and both photos supplied so far, including the two [Auto full flow](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#auto-full-flow-option-5) screens and the final [USB debugging Off](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#turn-off-usb-debugging) screen.

Save each finished image under `RDX-ReverseEngineering-public.wiki/` using the path shown. The numbers match comments in the guide files.

## Ready to capture

### At your laptop

**03 · [NixOS terminal](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#nixos)**

In the Nix shell, run `adb version`. Capture the shell prompt, command and version output together. Crop out your username, hostname and personal paths. The car can stay disconnected.

Save as `images/linux/nixos-adb-version.png`.

### In the parked car

**01 · [Dashboard overview](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home#before-you-go-to-the-car)**

Take one wide photo that shows the dashboard display and the touchpad with its three buttons in the same frame. Include the year, model and trim in the caption. The close-ups of the TLX touchpad and USB port are already in the guide.

Save as `images/head-unit/dashboard-overview.jpg`.

**08 · [Laptop authorization prompt](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#connect-the-cable)**

If the head unit asks **Allow USB debugging?** when you connect the laptop, capture the prompt before approving. Keep the checkbox and buttons visible. **Cover the entire key fingerprint.** This prompt asks whether to trust the laptop. Both **On** and **Off** settings are already pictured.

Save as `images/head-unit/allow-usb-debugging-prompt.png`. A clear photo with the same filename ending in `.jpg` also works.

**09 · [Head unit details](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#3-read-the-head-unit-details)**

Once the laptop is authorized, capture these three commands and their results together in one terminal screenshot.

```text
adb shell getprop ro.product.device
adb shell getprop ro.build.version.release
adb shell wm size
```

Keep the device code, Android release and **Physical size** readable. The existing compatibility screenshots show the utility’s summary. This image will show what the individual ADB commands return.

Save as `images/head-unit/adb-device-details.png`.

## Optional additions

These five screenshots would help readers check their progress. Capture them if you encounter these screens during setup.

| Guide | What to capture | Suggested path |
| --- | --- | --- |
| [Laptop connection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#troubleshoot-the-laptop-connection) | Show `adb devices` and `adb get-state` together. Hide the serial number and keep the `device` status visible. | `images/head-unit/adb-connection-check.png` |
| [Restore phone projection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection) | Show **USB Mode Switch** set to **CARPLAY** after restoring the port. The guide already shows **ADB**. | `images/head-unit/usb-mode-switch-carplay.png` |
| [Choose your main phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#choose-your-main-phone) | Show **Make main phone** before selecting the phone. Hide the device ID. The result is already pictured. | `images/post-install/make-main-phone.png` |
| [Bluetooth troubleshooting](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting#2-forget-the-car-on-your-phone) | Capture **Forget device** or **Unpair** on the Android phone. The guide already shows the car’s deletion prompt. | `images/bluetooth/forget-car-on-android.png` |
| [Hackura settings](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#main-screen) | Show the **Wireless Android Auto** status during an active wireless session. The guide already shows **ready** and **off**. | `images/settings/wireless-android-auto-connected.png` |

## On hold

**02 · [Windows setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup)**

Wait until the Windows instructions are ready. The planned screenshot shows the Platform-Tools folder with `adb.exe` and a PowerShell window with `adb version` and its output.

Save as `images/windows/platform-tools-and-adb-version.png`.

## Before publishing

- Keep originals outside the wiki. Remove location metadata and hide maps, notifications, account names, device identifiers, fingerprints and pairing codes in public copies.
- Use PNG for screenshots and JPEG for photos. Match the path, capitalization and extension in the guide.
- Replace the numbered comment in the guide with the image and descriptive alt text. Reuse the same path if another page needs the image.
- Verify the image on the published page, then remove the entry here and update the counts.

---

[← Previous · Wireless troubleshooting](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting) &nbsp; · &nbsp; [Next · Getting started →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home)
