# Linux setup

> **Get the Linux kit.** Download **HackuraTesterKit-T400c-Linux.zip** from the [Releases page](https://github.com/bustinjon/RDX-ReverseEngineering-public/releases/latest). If it isn’t listed, add Linux support to the standard kit with the [Linux installer guide](https://github.com/bustinjon/RDX-ReverseEngineering-public/blob/main/linux/README-LINUX.md). The Linux installer was contributed by [yeskoldj](https://github.com/yeskoldj).

[Getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home) › [Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) › **Linux**

Set up Android Debug Bridge (ADB) on Wi-Fi before going to the car. ADB lets your laptop communicate with the head unit over USB.

Choose [NixOS](#nixos) or [another Linux distribution](#other-linux-distributions) first. If the tools are ready, [open the utility](#run-the-linux-utility) or [check the connected car](#check-car).

The screenshots show **Hackura Tester Kit T400 for Linux**. Use the numbers below only if your menu matches. A launcher that asks for action names uses different commands.

## Other Linux distributions

If you have the T400 Linux kit, extract it to a writable folder and [open the utility](#run-the-linux-utility). On x86-64 Linux, the kit can download missing tools while you’re on Wi-Fi. Have Bash, curl, tar, unzip and the SHA checksum utilities available.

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

![The extracted T400 folder and the numbered Linux menu after running ./hackura.sh](images/linux/t400-utility-menu.png)

### Prepare the tools on Wi-Fi

Choose **6 · Setup toolchain** to check for PowerShell, Java 17 and the Android SDK. This option can start downloading missing tools immediately. Wait for **Linux prerequisites are ready**.

If you select **1 · Check car** before setup, you may see the prompt below. On a standard x86-64 Linux laptop, enter **Y** to download the listed tools into the kit’s `prereqs/` folder or **n** to cancel. On **NixOS**, cancel and check that you launched the kit from the [Nix shell](#nixos).

![Check car detects missing prerequisites and asks whether to download them](images/linux/missing-prerequisites-prompt.png)

### Connect the laptop

Take the laptop to the parked car and unplug your phone. Follow [Select ADB mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode) and [Authorize the laptop](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#2-authorize-the-laptop). When `adb devices` shows one entry marked `device`, leave the cable connected and return here.

[← Previous · Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) &nbsp; · &nbsp; [Next · Connect to the head unit →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit)

## Installation options

The T400 menu offers two ways to install Hackura. You only need one.

- **Manual (options 1–4)** lets you review the result of each step separately. Start with [Check car](#check-car).
- **[Auto full flow (option 5)](#auto-full-flow-option-5)** combines steps 1–4 in one run. Skip this option if you’ve already completed the manual installation.

## Check car

Choose **1 · Check car**.

Look for **Car connected**. The utility can display **Honda head unit** even when connected to an Acura. **Hackura is not installed** is expected on a first connection. If the car isn’t detected, [confirm the head unit responds to ADB and try alternate USB connections](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#troubleshoot-the-laptop-connection) before continuing.

![Option 1 confirms the head unit is connected and shows the current Hackura and Wi-Fi status](images/linux/check-car-connected.png)

## Check compatibility

Press **Enter**, then choose **2 · Compatibility**. The utility compares the device, Android version, screen size and factory apps with a tested profile. It saves the report under `installer/reports/`.

![Option 2 shows a matching Acura gen1CBD_HS head unit and a 1920 by 720 display](images/linux/head-unit-compatibility-match.png)

- **This head unit matches a tested head unit** means the profile checks passed. Confirm your model year in the [vehicle matrix](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home#vehicle-compatibility).
- **Differences or missing results** mean stop. Keep the report for troubleshooting. Check for personal details before sharing it.

**Only checking your car?** Press **Enter**, choose **0** and [restore phone projection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection). You’re done.

## Build the Hackura app

Press **Enter**, then choose **3 - Build from car**. The utility extracts the platform credentials from the native Android Auto app, then uses these credentials to build the new Hackura app.

![Option 3 downloads the factory AA app, extracts its platform credentials, then builds the Hackura app](images/linux/build-complete.png)

## Install or update an existing package

Use **4 · Install / Update** only after a match and with your own trusted package already in `installer/app/`. You need `hackura.apk`, `build.json` and the corresponding `known-builds.json`. If those files are missing, stop here.

1. Keep the vehicle parked, phone unplugged and laptop connected in ADB mode. On the car, go to **Settings → Connections → Android Auto**, choose your phone and [select **Disable**](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto) to prevent the factory receiver competing with Hackura.
2. Choose **4** and check the build label. The utility grants access to secure settings and enables an accessibility service for automatic startup. Enter **Y** only if you accept those changes.
3. Wait for **Hackura T400 is installed** or the equivalent message for your build. **App installed and verified** appears before startup configuration finishes. If you see an error, run **Check car** again before retrying.

![Option 4 shows the confirmation prompt, package verification, startup configuration and final installation message](images/linux/installation-complete.png)

Once you see the installation message, skip to [After installation](#after-installation).

## Auto full flow (option 5)

**Compatibility check (2/4).** The last line confirms that the head unit matches a tested profile. Installation is still in progress.

![Option 5 at step 2 of 4, showing a matching Acura head unit and a 1920 by 720 display](images/linux/auto-flow-compatibility.png)

**Installation complete.** Look for `AUTO COMPLETE: Steps 1-4 all succeeded.` If the run stops early, record the step number and error message. Wait for a successful installation before setting up your phone.

![The terminal reports AUTO COMPLETE and confirms that all four steps succeeded](images/linux/auto-flow-complete.png)

## After installation

After either method succeeds, press **Enter** and choose **0**. Continue to [Post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup) to restore the USB port, add Hackura to Home and set up your phone.

[← Installation options](#installation-options) &nbsp; · &nbsp; [Next · Post-install setup →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup)

## Uninstall

This is a separate procedure for removing Hackura. Skip it if you want to keep using the app.

1. Reconnect the laptop in [ADB mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode), leave the phone unplugged and confirm the connection with **1 · Check car**.
2. Choose **7 · Uninstall**. Read the prompt and enter **Y** if you want to remove Hackura.
3. If prompted, turn **Wireless Android Auto** off in Hackura settings. Confirm on the laptop only after the car displays **Off**.
4. Wait for **Hackura is removed and the car settings it changed are back**. Press **Enter** and choose **0**.

![Option 7 asks for confirmation, restores Wi-Fi settings and reports that Hackura was removed](images/linux/uninstall-and-restore-settings.png)

[Restore the USB port](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection), re-enable your phone in **Settings → Connections → Android Auto** and restart the car. Check that factory projection works again.

[Back to the menu](#run-the-linux-utility)

---

**Laptop setup**

[← Previous · Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup) &nbsp; · &nbsp; [Next · Connect to the head unit →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit)

**Installation**

[← Previous · Head unit](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#2-authorize-the-laptop) &nbsp; · &nbsp; [Next · Post-install setup →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup)
