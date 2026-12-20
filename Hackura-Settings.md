# Hackura settings

[Getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home) › [Post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup) › **Settings**

With the car parked and Hackura open, **hold Sideview**. It’s the rectangular button to the right of Home [above the touchpad](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#1-select-adb-mode). Press **Back** to return from a submenu or leave settings.

This guide follows **0.9-T400**. The version appears in the upper-right corner. **AA** means Android Auto. In the menus, **Honda** refers to the car’s built-in system, including on an Acura.

[Main screen](#main-screen) · [Buttons](#buttons) · [Phone & devices](#phones) · [Developer](#developer)

| I want to… | Where to go |
| --- | --- |
| Use a cable for just one phone | [Phones](#phones) → select that phone until it says **USB only**. |
| End a wireless session | [Main screen](#main-screen) → turn **Wireless Android Auto** off. |
| Change what Sideview or Talk does | [Buttons](#buttons) → choose a short press or a hold. |
| Make map guidance quieter than music | [Main screen](#main-screen) → enable **Separate navigation volume**. |
| Fix a wireless connection that stays on **ready** | [Check Bluetooth and re-pair your phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting). |
| Check a wireless audio issue | [Developer](#wireless-and-audio) → review **Audio stutter fix**. |

## Main screen

Select a row to toggle it or cycle through its choices. A **>** opens another menu. If a change isn’t apparent, reconnect the phone. The screenshots show one setup, and your values may differ.

![Hackura settings with Wireless Android Auto on and ready, display and touchpad options, and three submenus](images/settings/main-menu-wireless-ready.png)

| Setting | What it does |
| --- | --- |
| **Wireless Android Auto** | Switches wireless projection on or off for all phones. **Ready** means Hackura is waiting for a connection. Turning it off ends the wireless session and returns Wi-Fi control to the car. USB remains available for phones that allow it. |
| **Volume popup** | Shows the volume level over Android Auto when you change it. |
| **Volume popup size** | Cycles through **Small**, **Medium** and **Large**. Turn the popup on to see the change. |
| **Day / Night / Auto** | Forces light or dark map colors, or follows the car’s day/night signal in **Auto**. |
| **Absolute touchpad** | Maps your finger’s position on the pad to a position on the screen. Turn it off for directional movement between items. |
| **Steady cursor** | Reduces small pointer movements caused by finger jitter. |
| **Side-strip scroll** | Uses the narrow strip on the right of the touchpad to scroll lists in the main pane. |
| **Separate navigation volume** | Lets spoken directions use a different volume from media. Adjust the volume during a guidance prompt to change that level. |
| **Buttons** | Opens the [control assignments](#buttons) for the touchpad, console and steering wheel. |
| **Phone & devices** | Opens [phone selection and connection modes](#phones). |
| **Developer** | Opens [advanced settings and diagnostics](#developer). |
| **Reset all** | Select once to show **Tap again to reset everything**. Select again within **four seconds** to confirm, or wait for the prompt to expire. |

**What Reset all changes in T400.** It restores the standard display size, automatic map colors, medium volume popup and default switches. It also attempts to turn **Start without laptop** back on. It leaves the main phone, wireless channel and audio stutter level in place. To choose another phone, use **Clear main phone** instead.

<details>
<summary>What does wireless off look like?</summary>

![Wireless Android Auto set to off in the top-left row](images/settings/wireless-android-auto-off.png)

The first row shows the global switch. The orange **No phone detected** message reports the current connection separately.

</details>

## Buttons

A **press** is a quick tap. A **hold** is a long press. The side-panel button is Sideview. Changes to Sideview presses and Talk take effect on the next phone connection.

![Buttons page showing the six controls on the left and four media and Talk controls on the right](images/settings/button-assignments.png)

| Button setting | What happens when enabled |
| --- | --- |
| **Home: Honda Home** | Pressing Home minimizes projection and opens the car’s Home screen. Off disables Hackura’s Home shortcut. |
| **Hold Back: Honda screen** | Holding Back minimizes Hackura to reveal the car’s screen. When off, a long press sends an ordinary Back action to Android Auto. |
| **Side panel, AA hidden: back to AA** | Press Sideview once to bring a hidden Android Auto session back to the foreground. |
| **Side panel, AA showing: Gemini** | Press Sideview once while Android Auto is visible to open Gemini. You can enable both Sideview press actions because they apply in different situations. |
| **Hold side panel: Settings** | Hold Sideview to open Hackura settings. **Keep this on** to retain the shortcut. |
| **Hold skip-forward: map colours** | Hold skip-forward to cycle the same map color choices as **Day / Night / Auto**. |
| **Console and wheel skip: tracks** | Sends previous and next track presses to the phone. Off leaves those controls to the car. |
| **Knob and power: play / pause** | Press the knob or power button to pause or resume playback. |
| **Talk button press: Gemini** | A quick press of the steering-wheel Talk button invokes Gemini instead of the factory voice assistant. |
| **Talk button hold: Gemini** | A long press invokes Gemini. For a hold-only shortcut, enable this and turn **Talk button press** off. |

## Phones

Open **Phone & devices** from the main screen. For a first connection, follow [Choose your main phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#choose-your-main-phone). Keep [factory Android Auto disabled](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto) for phones you want Hackura to handle.

![Phone and devices showing the last plugged-in phone set to USB plus Wireless and the Clear main phone control](images/settings/main-phone-usb-and-wireless.png)

**Each phone row is a button.** Selecting it advances one step through the modes below and then starts again. **Last plugged in** identifies the most recent USB connection.

| Mode | USB | Wireless |
| --- | --- | --- |
| **USB + Wireless** | Yes | Yes |
| **USB only** | Yes | No |
| **Wireless only** | No | Yes |
| **Off** | No | No |

Wireless also requires **Wireless Android Auto** on the main screen and an active [Bluetooth connection to the car](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#go-wireless). Turning a phone **Off** makes Hackura ignore it. It doesn’t re-enable factory Android Auto.

| Control | When to use it |
| --- | --- |
| **Make main phone** | During setup, select the recently connected phone you want Hackura to handle automatically. |
| **Refresh list** | While choosing a main phone, plug it in by USB and refresh if it hasn’t appeared. |
| **Clear main phone (start over)** | Stops wireless projection, clears the main phone and additional USB selections, and returns to phone setup. For a single phone, change its mode instead. |

## Developer

Open **Hackura settings → Developer**. This is Hackura’s own menu. Leave the car’s diagnostic menus closed. Note the current value before changing a setting and test one change at a time while parked.

![Developer screen with startup and vehicle controls on the left, diagnostics in the middle and wireless settings on the right](images/settings/developer-options.png)

**Reading the status line.** **Auto-accept is ON** means the accessibility helper is enabled. **Connected** means the helper has observed button events. This status describes the helper, not the phone’s Bluetooth or Wi-Fi connection.

### Vehicle integration and startup

| Setting | What it does |
| --- | --- |
| **Honda audio source** | Registers Hackura as a source in the car’s audio system so console and steering-wheel media controls can reach the phone. Check this if skip or play/pause doesn’t work. |
| **Track info to Honda** | Sends the current title and artist to the car’s display. |
| **Turn-by-turn to Honda** | Sends navigation instructions to supported factory displays or the instrument cluster. |
| **Remember this phone** | Tries to select **Use by default** when the USB permission dialog names Hackura. Use **Phone & devices** to choose the main phone. |
| **Start AA while driving** | Controls whether a new Android Auto session can start while the vehicle is moving. Make changes and test connections while parked. |
| **Start without laptop** | Starts Hackura when the car powers on. This requires the one-time permission granted during setup. Check the status line for a missing-permission message. |
| **Turn auto-accept on now** | Makes a one-time attempt to enable the accessibility helper for USB prompts and button input. Read **Last attempt** in the header for the result. |

### Display and diagnostics

| Setting | What it does |
| --- | --- |
| **Auto-dismiss Honda warning** | Automatically selects **Dismiss** on the factory “Non authorized” startup warning. Turn it off if you want to review the message yourself. |
| **Stuck-screen protection** | If projected video stops updating, shows the car’s screen and requests fresh video from the phone. |
| **Screen size** | Switches between **Standard** and **Smaller** for the size of onscreen controls and text. The physical panel resolution stays the same. |
| **Save logs** | Saves recent diagnostic messages to a timestamped file on the head unit. Use it soon after an issue. Review logs for device or personal details before sharing. |
| **Car GPS to phone** | Supplies vehicle GPS data to the phone during projection. Off leaves location handling to the phone. |

### Wireless and audio

| Setting | What it does |
| --- | --- |
| **Wireless: wait 30 s after boot (test)** | Delays wireless startup by 30 seconds after the car powers on. Use it to check whether a problem occurs only immediately after startup. |
| **Fewer car Wi-Fi scans** | Slows background Wi-Fi scanning while wireless projection runs to reduce interruptions. The car’s normal scan settings are restored when the service stops. |
| **Wireless start-up logo** | Shows the Hackura logo while the wireless video stream settles. Turn it off to see the first frames as they arrive. |
| **Wireless channel** | Chooses the 5 GHz Wi-Fi channel, **149** or **36**. T400 defaults to **149**. Restart wireless projection after a change. |
| **Audio stutter fix** | Cycles through **Off**, **Low**, **High** and **Max**. Higher levels let the phone send more audio ahead to help playback recover after a Wi-Fi gap. Restart wireless projection after a change. |
| **Wireless test** | Starts or stops a temporary diagnostic wireless session and displays its status. Leave it off for everyday use. |

**To apply a channel or stutter change**, press **Back**, switch **Wireless Android Auto** off, then on again. This interrupts the current wireless session. Reconnect and check whether the symptom changed.

[Return to the main screen](#main-screen)

---

[← Previous · Post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup) &nbsp; · &nbsp; [Next · Wireless troubleshooting →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting)
