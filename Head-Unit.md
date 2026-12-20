# Connect to the head unit

[Getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home) › [Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) › **3 of 3**

Park the vehicle and keep the infotainment system powered. Leave both the phone and laptop unplugged. Use the terminal you prepared during [laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup).

## 1. Select ADB mode

Write down the original settings before changing them. If a menu differs from the screenshots, stop and leave the other diagnostic settings alone.

Find the three buttons directly above the touchpad. From left to right, they’re **Back** (curved arrow), **Home** (house) and **Sideview** (rectangle).

![Back, Home and Sideview buttons along the top edge of the touchpad](images/head-unit/tlx-touchpad-back-home-sideview.jpg)

> **Photo: 2023 Acura TLX.** The touchpad and button layout may differ on an Acura RDX.

**A. Open Dealer Diagnostics.** Hold **Back + Home + Sideview** together until this screen appears. Release the buttons and select the lower option, **Detail Information & Setting**.

![Dealer Diagnostics with Detail Information & Setting below Self-Diagnosis Mode](images/head-unit/dealer-diagnostics-menu.png)

**B. Open Developer Diagnostics.** When you see the grid below, hold **Back + Home + Sideview** together again.

![Detail Information & Setting grid before the second button hold](images/head-unit/detail-information-and-settings.png)

**C. Select USB Mode Switch** in the top-left corner.

![Developer Diagnostics with USB Mode Switch in the upper left](images/head-unit/developer-diagnostics-usb-mode.png)

**D. Record the current mode**, usually **CARPLAY**. Select **ADB**. The screen below shows the result. Return to Home.

![USB Mode Switch set to ADB](images/head-unit/usb-mode-switch-adb.png)

## 2. Authorize the laptop

### Check USB debugging

USB Mode Switch controls the port. USB debugging is a separate setting. If debugging is already on, go to [Connect the cable](#connect-the-cable).

Open **Settings → System → About**. Scroll down to **Developer Options**.

<details>
<summary>Show the path from Home to Developer Options</summary>

![Home screen with the Settings gear at lower right](images/head-unit/acura-home-screen.png)

![Settings with System selected](images/head-unit/settings-system-menu.png)

![System menu with About selected](images/head-unit/system-about-menu.png)

![About screen with Developer Options at the bottom](images/head-unit/about-developer-options.png)

</details>

<details>
<summary>Developer Options is missing</summary>

Return to **Developer Diagnostics** using steps A and B above. Find **Enable Developer Option** and check the current state. If you need to enable it, record the original state so you can restore it later.

![Enable Developer Option in the left column of Developer Diagnostics](images/head-unit/enable-developer-option-menu.png)

![Developer Option Mode showing Enabled](images/head-unit/developer-option-enabled.png)

Return to **Settings → System → About** and look for **Developer Options** again.

</details>

In **Developer Options**, select **USB debugging**. Note the current value. If it was off, select **On** for this session.

![USB debugging highlighted in Developer Options](images/head-unit/developer-options-usb-debugging.png)

![USB debugging with On selected](images/head-unit/usb-debugging-enabled.png)

### Connect the cable

Use the USB port immediately **to the right of AUX**, marked with phone and USB symbols. The black braided cable in the photo shows where to plug in. The port to the left of AUX is for charging only.

![Black cable plugged into the phone data port immediately to the right of AUX in the center console](images/head-unit/tlx-console-usb-data-port.jpg)

> **Photo: 2023 Acura TLX.** The USB port location and labeling may differ on an Acura RDX.

Connect the laptop to that port and return to the Home screen. Run the following command.

```text
adb devices
```

If **Allow USB debugging?** appears on the head unit, approve only the laptop you just connected. For a one-time check, leave **Always allow** unchecked. Run `adb devices` again.

<!-- Photo 08 | Debugging prompt with the fingerprint hidden. -->

### Troubleshoot the laptop connection

**Known issue, still unresolved.** Multiple users have reported trouble connecting a laptop to the head unit over USB. Some have succeeded with a USB hub. There’s no confirmed cause or universal fix.

First, check the connection directly from the terminal you use for Hackura. Unplug your phone, close any Android emulators and confirm the car is in [ADB mode](#1-select-adb-mode) with [USB debugging on](#check-usb-debugging).

```bash
adb devices
```

Continue only when there’s one entry with the status **device**. The first column identifies the device. Keep it private.

| Result | What to do |
| --- | --- |
| List is empty | Recheck ADB mode, the projection port and the cable. Try a known data cable. |
| `unauthorized` | Return to Home and look for the approval prompt. Reconnect the cable if needed. |
| `offline` | Wait for the display to finish starting up, reconnect and repeat the check. |
| `no permissions` | Check your Linux host’s USB permissions. See [NixOS setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#nixos) if applicable. |
| Several entries | Unplug other devices and close emulators before continuing. |

**Confirm that the head unit responds.** With just the car connected, run these read-only commands one at a time.

```bash
adb get-state
adb shell getprop ro.product.device
```

The first should print `device`. The second should return the head unit’s device code, such as `gen1CBD_HS` on the reference RDX. Your code may differ. If both commands work, try **Check car** again from the same terminal. If only Hackura fails, record the exact error and the output of `adb version` before changing hardware.

**If the car doesn’t appear, drops out or fails to answer**, try different combinations of laptops, data cables and USB ports. Change one thing at a time so you can tell what helped.

1. Keep the car’s projection port the same. Try a different USB port on the laptop, then a second cable known to transfer data.
2. Try a **USB hub** between the laptop and the car. Plug the hub into the laptop and connect the car’s data cable to the hub. If you started with a hub, also try a direct connection.
3. Try another laptop with ADB set up. Test both cables with and without the hub. Watch for a new **Allow USB debugging?** prompt when changing laptops.

After each change, repeat `adb devices`. Once the head unit appears as `device`, repeat the two read-only checks above. Keep a note of which combination worked. Remove device serials from any output you share.

If you stop here, [restore the USB mode](#4-restore-phone-projection) before leaving the car.

**Using the T400 Linux kit?** Leave the laptop connected and [return to the Linux installation options](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#installation-options). To read the head unit details with ADB only, continue below.

[Next · Install on Windows →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup#build-and-install) &nbsp; · &nbsp; [Next · Linux installation options →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#installation-options)

## 3. Read the head unit details

These commands read three values. Run them one at a time and record each result.

```text
adb shell getprop ro.product.device
adb shell getprop ro.build.version.release
adb shell wm size
```

| Command ending | What it tells you | Example from the RDX profile |
| --- | --- | --- |
| `ro.product.device` | Device code | `gen1CBD_HS` |
| `ro.build.version.release` | Android version | `5.1.1` |
| `wm size` | Physical display resolution | `Physical size: 1920x720` |

Record any differences as shown. If the screen command prints two sizes, use the **Physical size** line. These examples describe the reference vehicle. They don’t establish compatibility with another car.

<!-- Screenshot 09 | Three commands and their results, with identifying information cropped. -->

## 4. Restore phone projection

1. Disconnect the laptop and leave the phone unplugged.
2. Hold **Back + Home + Sideview**, select **Detail Information & Setting**, then hold the three buttons again.
3. Open **USB Mode Switch** and restore the original port setting, usually **CARPLAY**. Return to Home.

**Just installed Hackura?** Leave the phone unplugged and continue to [post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup). You’ll [turn off USB debugging](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#turn-off-usb-debugging) just before pairing your phone.

**Only checking the car or uninstalling?** If you turned USB debugging on, open **Settings → System → About → Developer Options → USB debugging** and select **Off**. If you changed **Enable Developer Option**, restore its original state as well. Reconnect your phone to the projection port and confirm it works as it did before.

**CARPLAY controls both Android Auto and Apple CarPlay** on the documented RDX units. If Android Auto worked before and now the phone only charges, check that you restored **CARPLAY**. There is no separate Android Auto option in this menu.

If you already restored phone projection, [reconnect in ADB mode](#1-select-adb-mode) before running **Check car**.

---

[← Previous · Linux](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#connect-the-laptop) &nbsp; · &nbsp; [← Previous · Windows](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup) &nbsp; · &nbsp; [Next · Install on Windows →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup#build-and-install) &nbsp; · &nbsp; [Next · Linux installation options →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#installation-options)
