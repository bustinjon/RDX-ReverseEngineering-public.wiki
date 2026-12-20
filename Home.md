# Getting started with Hackura

Hackura brings full-screen Android Auto to compatible Acura displays. Start with the [vehicle compatibility table](#vehicle-compatibility), then follow the guides in order.

**Already installed?** Jump to [phone setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup), [Hackura settings](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings) or [troubleshooting](#troubleshooting).

## Follow the guide

### First connection

| Step | What to do |
| --- | --- |
| **1. [Getting started](#before-you-go-to-the-car)** | Check your model year, gather your cables and locate the car’s controls. |
| **2. [Laptop setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup)** | Choose [Windows](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup), [Linux](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup) or [NixOS](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#nixos). Download the tools on Wi-Fi before you go to the car. |
| **3. [Connect to the head unit](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit)** | Select [ADB mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode), [authorize the laptop](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#2-authorize-the-laptop) and confirm that the car appears in the device list. |

### Installation and phone setup

| Guide | What to do |
| --- | --- |
| [Build and install on Windows](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup#build-and-install) | Check compatibility, build Hackura from your car and install it, all in one window. |
| [Check the car on Linux](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#check-car) | If you’re only checking the car, [check compatibility](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#check-compatibility) and [restore phone projection](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection) when you finish. |
| [Linux installation options](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#installation-options) | Choose either the manual steps (1–4) or [Auto full flow (option 5)](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#auto-full-flow-option-5). For a [manual install or update](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#install-or-update-an-existing-package), use your own trusted package. |
| [Post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup) | [Add Hackura to Home](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#add-hackura-to-home), [disable factory Android Auto](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto) for your phone and [turn off USB debugging](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#turn-off-usb-debugging). Then [connect by USB](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#choose-your-main-phone) before [going wireless](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#go-wireless). |
| [Hackura settings](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings) | Adjust the display and touchpad, assign [buttons](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#buttons), choose [phone modes](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#phones) or look up [Developer options](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#developer). |

### Troubleshooting

| What’s happening? | Where to start |
| --- | --- |
| The laptop can’t see the car | [Test ADB and try another cable, laptop or USB hub](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#troubleshoot-the-laptop-connection). Multiple users have reported this issue. It remains unresolved. |
| The factory app opens or Hackura won’t start automatically | [Check the factory setting and main phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#if-something-doesnt-work). |
| USB works but wireless stays on **ready** | [Troubleshoot Bluetooth and re-pair your phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting). |
| Wireless connects but audio breaks up | [Review wireless and audio settings](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#wireless-and-audio). |

To remove Hackura and return to factory projection, follow the [Windows](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Windows-Setup#uninstall) or [Linux](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#uninstall) uninstall guide.

## Vehicle compatibility

| Vehicle | Model years | Hackura support |
| --- | --- | --- |
| Acura RDX | 2019–2021 | **Supported** |
| Acura RDX | 2022–2026 | **Not Supported**\* |
| Acura TLX | 2021–2023 | **Supported** |
| Acura TLX | 2024–2025 | **Not Supported**\* |
| Acura MDX | 2022–2024 | **Unknown** |
| Acura MDX | 2025–2026 | **Not Supported**\* |

\* Full-screen Android Auto is already available from Acura.

The touchpad and USB port photos show a **2023 Acura TLX** and may look different on an RDX. If your menus differ, stop and record what you see. A successful ADB connection alone does not confirm compatibility.

## Before you go to the car

- Use a charged laptop and a **USB data cable** suitable for your laptop and the vehicle’s Android Auto / CarPlay port. A cable that only charges won’t work.
- Bring your usual phone and its cable for the final check. Disconnect the phone before starting.
- Locate **Back**, **Home** and **Sideview**. Sideview is the side-panel button.
- Work while parked, with permission to service the vehicle. Allow time to return the USB port to its original setting before driving.

<!-- Photo 01 | Dashboard overview with display and controls in the same frame. -->

## Credits

This guide was written and illustrated by [@jefflikesbagels](https://github.com/jefflikesbagels). The Linux installer was built by [Yeremi Rosa (@yeskoldj)](https://github.com/yeskoldj).

## Contribute

Use the [photo and screenshot checklist](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Photo-Checklist) to see which images the guide still needs.

---

[Next · Set up your laptop →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Laptop-Setup)
