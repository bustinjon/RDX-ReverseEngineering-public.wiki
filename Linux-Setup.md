# Linux setup

[Getting started](https://github.com/jefflikesbagels/hackura-docs/wiki/Home) › [Laptop setup](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup) › **Linux**

Set up Android Debug Bridge (ADB) on Wi-Fi before going to the car. ADB lets your laptop communicate with the head unit over USB.

**Using NixOS?** Start with the [NixOS instructions](#nixos) below.

## Other Linux distributions

If `adb version` already works, go to [Check your setup](#check-your-setup). Otherwise, use your distribution’s Android platform-tools package or download **SDK Platform-Tools for Linux** from [Android Developers](https://developer.android.com/tools/releases/platform-tools).

For the ZIP download, extract the archive and open a terminal in the directory containing `adb`. Run the following in that terminal.

```bash
export PATH="$PWD:$PATH"
```

Keep this terminal open. The path change ends when you close it.

Continue to [Check your setup](#check-your-setup).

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

## Check your setup

Run both commands in the same window, with the laptop disconnected from the car.

```bash
adb version
adb devices
```

The first command should print **Android Debug Bridge version**. The second should print **List of devices attached**. An empty list is expected at this point. A first-run message about starting the ADB daemon is normal.

- **Command not found or not recognized** — Return to the terminal where you set up ADB. On NixOS, make sure the Nix shell is still open.
- **Another device is listed** — Unplug other Android devices and close running emulators. Run `adb devices` again so you can recognize the new entry at the car.

Keep these instructions available offline. Take the laptop and cable to the parked vehicle.

[← Getting started](https://github.com/jefflikesbagels/hackura-docs/wiki/Home) · [Next → Connect to the head unit](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit)
