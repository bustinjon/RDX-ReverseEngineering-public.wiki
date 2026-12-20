# Getting started with Hackura

Hackura brings full-screen Android Auto to compatible Acura displays. This guide walks you through a first connection to the **head unit**, the computer behind the dashboard display.

By the end, you’ll have confirmed whether your laptop can communicate with the head unit, recorded its software version and screen size, and restored the USB port for normal phone use.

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

The T400 and T400b notes describe tests on the **2019 and 2021 Acura RDX**. The touchpad and USB port photos show a **2023 Acura TLX** and may look different on an RDX. If your menus differ, stop and record what you see. A successful ADB connection alone does not confirm compatibility.

## Follow the guide

**Already installed Hackura?** [Add it to Home, disable factory Android Auto and set up your phone](https://github.com/jefflikesbagels/hackura-docs/wiki/Post-Install-Setup).

| Step | What you’ll do | When you’re ready to move on |
| --- | --- | --- |
| 1 · [Getting started](#before-you-go-to-the-car) | Gather your equipment and identify the controls. | You can locate the three buttons and the phone projection port. |
| 2 · [Set up your laptop](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup) | Set up ADB on [Linux](https://github.com/jefflikesbagels/hackura-docs/wiki/Linux-Setup), including [NixOS](https://github.com/jefflikesbagels/hackura-docs/wiki/Linux-Setup#nixos). [Windows](https://github.com/jefflikesbagels/hackura-docs/wiki/Windows-Setup) instructions are coming soon. | The terminal prints the ADB version. |
| 3 · [Connect to the head unit](https://github.com/jefflikesbagels/hackura-docs/wiki/Head-Unit) | Select USB mode, authorize the laptop and check the display. | You’ve recorded the results and confirmed phone projection works again. |

**Already up and running?** Browse [Hackura settings](https://github.com/jefflikesbagels/hackura-docs/wiki/Hackura-Settings) for touchpad, button, phone and wireless options.

## Before you go to the car

- Use a charged laptop and a **USB data cable** suitable for your laptop and the vehicle’s Android Auto / CarPlay port. A cable that only charges won’t work.
- Bring your usual phone and its cable for the final check. Disconnect the phone before starting.
- Locate **Back**, **Home** and **Sideview**. Sideview is the side-panel button.
- Work while parked, with permission to service the vehicle. Allow time to return the USB port to its original setting before driving.

<!-- Photo 01 | Dashboard overview with display and controls in the same frame. -->

[Next → Set up your laptop](https://github.com/jefflikesbagels/hackura-docs/wiki/Laptop-Setup)

---

Contributing photos or screenshots? See the [capture checklist](https://github.com/jefflikesbagels/hackura-docs/wiki/Photo-Checklist).
