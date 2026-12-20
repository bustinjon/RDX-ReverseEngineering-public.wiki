# Linux setup

[Getting started](https://github.com/jefflikesbagels/hackura-docs/wiki/Home) › [Laptop setup](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup) › **Linux**

Set up Android Debug Bridge (ADB) on Wi-Fi before going to the car. ADB lets your laptop communicate with the head unit over USB.

Choose [NixOS](#nixos) or [another Linux distribution](#other-linux-distributions) first. If the tools are ready, [open the utility](#run-the-linux-utility) or [check the connected car](#check-car).

The screenshots show **Hackura Tester Kit T400 for Linux**. Use the numbers below only if your menu matches. A launcher that asks for action names uses different commands.

## Other Linux distributions

If you have the T400 Linux kit, extract it to a writable folder and [open the utility](#run-the-linux-utility). On x86-64 Linux, the kit can download missing tools while you’re on Wi-Fi. Have Bash, curl, tar, unzip and the SHA checksum utilities available.

<details>
<summary>Only checking the USB connection with ADB?</summary>

Use your distribution’s Android platform-tools package or download [SDK Platform-Tools for Linux](https://developer.android.com/tools/releases/platform-tools). For the ZIP download, open a terminal in the extracted folder containing `adb` and run this command.

```bash
export PATH="$PWD:$PATH"
```

Keep the terminal open and go to [Check your setup](#check-your-setup). You can follow the [head unit guide](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit) without the tester kit.

</details>

## NixOS

Before proceeding, paste this entire command into a terminal and run it. Keep the resulting shell open for the rest of the guide.

The command uses a pinned version of nixpkgs to provide PowerShell, Java 17, Android SDK platform 33 and Build Tools 32.0.0. **It enables unfree packages for this environment and accepts the [Android SDK license](https://developer.android.com/studio/terms).** Review the terms before running it.

```bash
nix-shell -E '
let
  pkgs = import (builtins.fetchTarball
    "https://github.com/NixOS/nixpkgs/archive/23bf3288d87fd6d46b0f2ef6e7050b770839f5d6.tar.gz"
  ) {
    config = {
      allowUnfree = true;
      android_sdk.accept_license = true;
    };
  };

  android = pkgs.androidenv.composeAndroidPackages {
    platformVersions = [ "33" ];
    buildToolsVersions = [ "32.0.0" ];
    includeCmake = false;
    includeEmulator = false;
    includeNDK = false;
  };

in pkgs.mkShellNoCC rec {
  packages = [
    pkgs.powershell
    pkgs.temurin-bin-17
    android.androidsdk
  ];

  JAVA_HOME = "${pkgs.temurin-bin-17}";
  ANDROID_HOME = "${android.androidsdk}/libexec/android-sdk";
  ANDROID_SDK_ROOT = ANDROID_HOME;

  shellHook = "
    export PATH=$ANDROID_HOME/build-tools/32.0.0:$PATH
  ";
}'
```

If ADB reports **no permissions** after connecting, check the host USB access guidance in the [NixOS Android guide](https://wiki.nixos.org/wiki/Android#ADB_setup).

<!-- Screenshot 03 | Nix shell and ADB version output. -->

## Run the Linux utility

### Open the menu

Open a terminal in the extracted folder containing `hackura.sh`. On NixOS, use `cd` to enter that folder **in the Nix shell you opened above**. Run these commands with the laptop disconnected from the car.

```bash
ls
chmod +x ./hackura.sh
./hackura.sh
```

Look for **Hackura Tester Kit (T400) - Linux**. At **Choose an option [0-9]**, enter a number and press **Enter**. When an action finishes, press **Enter** to return to the menu. Choose **0** to exit.

![The extracted T400 folder and the numbered Linux menu after running ./hackura.sh](linux_screenshots/Screenshot_20261220_103418.png)

### Prepare the tools on Wi-Fi

Choose **6 · Setup toolchain** to check for PowerShell, Java 17 and the Android SDK. This option can start downloading missing tools immediately. Wait for **Linux prerequisites are ready**.

If you select **1 · Check car** before setup, you may see the prompt below. On a standard x86-64 Linux laptop, enter **Y** to download the listed tools into the kit’s `prereqs/` folder or **n** to cancel. On **NixOS**, cancel and check that you launched the kit from the [Nix shell](#nixos).

![Check car detects missing prerequisites and asks whether to download them](linux_screenshots/Screenshot_20261220_103534.png)

Choose **0** to return to the terminal. If the kit downloaded its own copy of ADB, run this from the kit folder to make it available in the current terminal.

```bash
export PATH="$PWD/prereqs/android-sdk/platform-tools:$PATH"
```

## Check your setup

Run both commands in the same window, with the laptop disconnected from the car.

```bash
adb version
adb devices
```

The first command should print **Android Debug Bridge version**. The second should print **List of devices attached**. An empty list is expected at this point. A first-run message about starting the ADB daemon is normal.

- **Command not found or not recognized** — Return to the terminal where you set up ADB. On NixOS, make sure the Nix shell is still open.
- **Another device is listed** — Unplug other Android devices and close running emulators. Run `adb devices` again so you can recognize the new entry at the car.

### Connect the laptop

Take the laptop to the parked car and unplug your phone. Follow [Select ADB mode](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#1-select-adb-mode) and [Authorize the laptop](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#2-authorize-the-laptop). When `adb devices` shows one entry marked `device`, leave the cable connected and return here.

[← Previous · Laptop setup](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup) &nbsp; · &nbsp; [Next · Connect to the head unit →](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit)

## Check car

From the kit folder, run `./hackura.sh` again. Choose **1 · Check car**.

Look for **Car connected**. The utility can display **Honda head unit** even when connected to an Acura. **Hackura is not installed** is expected on a first connection. If the car isn’t detected, [confirm the head unit responds to ADB and try alternate USB connections](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#troubleshoot-the-laptop-connection) before continuing.

![Option 1 confirms the head unit is connected and shows the current Hackura and Wi-Fi status](linux_screenshots/Screenshot_20261220_103737.png)

## Check compatibility

Press **Enter**, then choose **2 · Compatibility**. The utility compares the device, Android version, screen size and factory apps with a tested profile. It saves the report under `installer/reports/`.

![Option 2 shows a matching Acura gen1CBD_HS head unit and a 1920 by 720 display](linux_screenshots/Screenshot_20261220_103812.png)

- **This head unit matches a tested head unit** means the profile checks passed. Confirm your model year in the [vehicle matrix](https://github.com/jefflikesbagels/hackura-docs/wiki/Home#vehicle-compatibility).
- **Differences or missing results** mean stop. Keep the report for troubleshooting. Check for personal details before sharing it.

**Only checking your car?** Press **Enter**, choose **0** and [restore phone projection](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#4-restore-phone-projection). You’re done.

## Install or update an existing package

Use **4 · Install / Update** only after a match and with your own trusted package already in `installer/app/`. You need `hackura.apk`, `build.json` and the corresponding `known-builds.json`. If those files are missing, stop here. This guide covers an existing package.

1. Keep the vehicle parked, phone unplugged and laptop connected in ADB mode. On the car, go to **Settings → Connections → Android Auto**, choose your phone and [select **Disable**](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup#disable-factory-android-auto) to prevent the factory receiver competing with Hackura.
2. Choose **4** and check the build label. The utility grants access to secure settings and enables an accessibility service for automatic startup. Enter **Y** only if you accept those changes.
3. Wait for **Hackura T400 is installed** or the equivalent message for your build. **App installed and verified** appears before startup configuration finishes. If you see an error, run **Check car** again before retrying.

![Option 4 shows the confirmation prompt, package verification, startup configuration and final installation message](linux_screenshots/Screenshot_20261220_103953.png)

Press **Enter** and choose **0**. Continue to [Post-install setup](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup) to restore the USB port, add Hackura to Home and set up your phone.

[← Previous · Check compatibility](https://github.com/jefflikesbagels/hackura-docs/wiki/Linux-Setup#check-compatibility) &nbsp; · &nbsp; [Next · Post-install setup →](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup)

## Uninstall

This is a separate procedure for removing Hackura. Skip it if you want to keep using the app.

1. Reconnect the laptop in [ADB mode](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#1-select-adb-mode), leave the phone unplugged and confirm the connection with **1 · Check car**.
2. Choose **7 · Uninstall**. Read the prompt and enter **Y** if you want to remove Hackura.
3. If prompted, turn **Wireless Android Auto** off in Hackura settings. Confirm on the laptop only after the car displays **Off**.
4. Wait for **Hackura is removed and the car settings it changed are back**. Press **Enter** and choose **0**.

![Option 7 asks for confirmation, restores Wi-Fi settings and reports that Hackura was removed](linux_screenshots/Screenshot_20261220_104246.png)

[Restore the USB port](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#4-restore-phone-projection), re-enable your phone in **Settings → Connections → Android Auto** and restart the car. Check that factory projection works again.

[Back to the menu](#run-the-linux-utility)

---

**Laptop setup**

[← Previous · Laptop setup](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup) &nbsp; · &nbsp; [Next · Connect to the head unit →](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit)

**Installation**

[← Previous · Head unit](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit#2-authorize-the-laptop) &nbsp; · &nbsp; [Next · Post-install setup →](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup)
