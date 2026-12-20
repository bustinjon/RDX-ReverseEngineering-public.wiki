# Windows setup

[Getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home) › [Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) › **Windows**

The Windows kit does everything in one window. It builds Hackura from your own car, then installs it. You need Windows 10 or 11 and a USB data cable.

[Get the kit](#get-the-kit) · [Download the build tools](#download-the-build-tools-on-wi-fi) · [Connect the car](#connect-the-car) · [Build and install](#build-and-install) · [Uninstall](#uninstall)

## Get the kit

1. Download **HackuraTesterKit-T400c.zip** from the [Releases page](https://github.com/bustinjon/RDX-ReverseEngineering-public/releases/latest).
2. Unzip it to a short path, such as `C:\HackuraKit`.
3. Open the folder and double-click **Hackura-Installer.cmd**. The Hackura Installer window opens.

## Download the build tools on Wi-Fi

Do this before you go to the car.

1. Click **Build from car**.
2. If you don’t already have Java 17 and the Android build tools, the installer offers to download them. Click **Yes**. The download is about 320 MB plus the Android packages. It goes into the kit’s own `prereqs` folder, and nothing is installed system-wide.
3. Wait for **Car not found**. That message is expected here. The tools are ready.

## Connect the car

1. Park the car, leave it switched on and unplug your phone.
2. Follow [Select ADB mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode) and [check USB debugging](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#check-usb-debugging).
3. Connect the laptop to the [phone data port](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#connect-the-cable) and return to the car’s Home screen.
4. If **Allow USB debugging?** appears on the car’s screen, approve it.
5. In the installer, click **Check car**. The top panel should show **Connected**.

**Car not found, offline or unauthorized?** Leave the cable connected and watch the car’s screen for the **Allow** prompt while the installer retries. If it still fails, try another cable, USB port or laptop, then see [laptop connection troubleshooting](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#troubleshoot-the-laptop-connection). That guide uses `adb` commands. The kit includes ADB, so you can open a terminal in the kit folder and run this instead of `adb devices`.

```powershell
.\installer\adb\adb.exe devices
```

## Build and install

1. Click **Compatibility**. This only reads the car and saves a report under `installer\reports\`. Continue if the head unit matches. If it doesn’t, stop and share the report with the developer.
2. Click **Build from car** and wait for **BUILD COMPLETE**. This takes about a minute.
3. On the car, [disable factory Android Auto](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto) for your phone if it’s already listed.
4. Click **Install / Update** and follow the prompts. Updating keeps your Hackura settings.
5. Disconnect the laptop, [restore phone projection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection) and continue to [post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup).

> **“Non authorized” warning.** The car may show this at startup because Acura didn’t sign the app. Select **Dismiss**. **Never select Remove all**, because that uninstalls Hackura.

## If something doesn’t work

| What you see | What to do |
| --- | --- |
| **Install / Update** is grayed out | Run **Build from car** first and wait for **BUILD COMPLETE**. |
| **Checksum mismatch** | The download was damaged and has been discarded. Click **Build from car** to try again. |
| The tools won’t download | Follow “Installing the prerequisites yourself” in `USING-THE-INSTALLER.md`, inside the kit. |
| The build failed on an older kit | Download the latest kit. Some earlier kits used a version of the Android tools that fails on Windows. |

## Uninstall

1. In Hackura settings on the car, turn **Wireless Android Auto** off.
2. Put the car back in [ADB mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode), connect the laptop and click **Check car**.
3. Click **Uninstall** and follow the prompts. Select **Return to stock** only if you don’t plan to reinstall. It also clears the car’s “Non authorized” warning history.
4. [Restore phone projection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection), then re-enable your phone under **Settings → Connections → Android Auto**.

## Keep your kit folder private

After a build, `work` holds credentials from your car, `owner-key` holds your signing key and `installer\app` holds your built app. Don’t share those folders. Send other people to the [Releases page](https://github.com/bustinjon/RDX-ReverseEngineering-public/releases/latest) for a clean kit.

<!-- Screenshot 02 | Hackura Installer window on Windows. -->

---

[← Previous · Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) &nbsp; · &nbsp; [Next · Connect to the head unit →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit)
