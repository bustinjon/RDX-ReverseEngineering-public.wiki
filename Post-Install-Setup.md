# Set up Hackura after installation

[Getting started](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Home) › [Head unit](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit) › **Post-install setup**

Keep the car parked and your phone unplugged. Disconnect the laptop and [restore the USB port to CARPLAY](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#4-restore-phone-projection) before starting. Leave the phone disconnected until you reach the USB setup below.

[Add Hackura to Home](#add-hackura-to-home) · [Disable factory Android Auto](#disable-factory-android-auto) · [Turn off USB debugging](#turn-off-usb-debugging) · [Choose your main phone](#choose-your-main-phone) · [Go wireless](#go-wireless)

## Add Hackura to Home

1. From the car’s Home screen, swipe **left to right** on the touchpad to open **All Apps**.
2. Find **Hackura**. If there’s already a house icon beside it, go back to Home and look for the shortcut.
3. Otherwise, press and hold **Hackura** until **Add to Home Page** appears. Place the icon where you want it.

![All Apps with Hackura highlighted and no house icon beside it](images/post-install/all-apps-hackura-selected.png)

<details>
<summary>See the placement screen and confirmation</summary>

Select a spot for Hackura on the Home page.

![Hackura selected under Add to Home Page](images/post-install/add-hackura-to-home-page.png)

Look for **App added to Home Page**. A house icon now appears beside Hackura in All Apps.

![Home icon beside Hackura and the App added to Home Page message](images/post-install/home-page-shortcut-confirmation.png)

</details>

Press **Home** to confirm the Hackura tile is there. The factory Android Auto icon can still appear beside it.

![Hackura in the upper-left corner of Home beside the Android Auto tile](images/post-install/home-screen-hackura-tile.png)

## Disable factory Android Auto

There are two separate settings. **Acura’s setting** controls whether the factory app launches for this phone. **Hackura’s setting** controls how Hackura connects. Keep the USB port in **CARPLAY** mode for phone projection.

1. On the car’s Home screen, open **Settings → Connections → Android Auto**.
2. Select your phone. The screenshots use a Pixel 8 Pro as an example.
3. If its row already says **Disable**, leave it there. Otherwise, select **Disable** at the bottom left, then return to the device list.

<details>
<summary>Find Android Auto in the car’s settings</summary>

![Connections highlighted in the factory Settings menu](images/post-install/acura-settings-connections.png)

![Android Auto highlighted under Connections](images/post-install/connections-android-auto-menu.png)

![Pixel 8 Pro with the factory Android Auto setting still showing Enable](images/post-install/factory-android-auto-phone-list.png)

</details>

![Disable selected under Start Android Auto when this device is connected](images/post-install/disable-factory-android-auto.png)

**Check the result.** The row should now say **Disable**. Leave other phones unchanged.

![Android Auto Devices showing Disable beside the Pixel 8 Pro](images/post-install/factory-android-auto-disabled.png)

If your phone isn’t listed, leave it unplugged for now. Check the list again when you [connect by USB](#choose-your-main-phone).

## Turn off USB debugging

Power the car off and back on with the phone unplugged. Wait for Home to appear.

As the last check before pairing your phone with Hackura, open **Settings → System → About → Developer Options → USB debugging** on the **head unit**. Select **Off** on the right. Leave **USB Mode Switch** set to **CARPLAY**.

![Head unit USB debugging screen with Off highlighted in orange on the right](images/post-install/usb-debugging-off.png)

## Choose your main phone

1. Connect your unlocked phone with a USB data cable to the [phone projection port](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#connect-the-cable). Follow any first-use prompts on the phone.
2. If your phone was missing from the [factory Android Auto list](#disable-factory-android-auto), check again and select **Disable** for that phone. If the car offers **Never** for automatic startup, choose it.
3. Open **Hackura** from Home if it doesn’t start automatically. In Hackura, **hold Sideview**, the rightmost of the three buttons above the touchpad. Select **Phone & devices** in the right column.

![Phone and devices highlighted in the right column of Hackura settings](images/post-install/select-phone-and-devices.png)

4. Choose **Make main phone** for your phone. If it’s missing, reconnect the cable and select **Refresh list** if available.
5. Read the mode beside the phone name. Select the phone row again only if you want to change modes. Each press cycles to another mode.

![Phone and devices showing the main phone set to USB plus Wireless, with the device ID hidden](images/settings/main-phone-usb-and-wireless.png)

**Clear main phone (start over)** removes the current selection. Leave it alone if the correct phone is already shown.

| Mode | When Hackura starts for this phone |
| --- | --- |
| **USB + Wireless** | With a cable or wirelessly. Choose this to try both. |
| **USB only** | When you plug the phone into the projection port. |
| **Wireless only** | Over Wi-Fi. Plugging in a cable alone won’t start Hackura. |
| **Off** | Hackura ignores this phone. |

For a wired check, select **USB only** or **USB + Wireless**, press **Back**, then unplug and reconnect the phone. Confirm that full-screen Android Auto opens and audio plays. If you changed **Enable Developer Option** in [Developer Diagnostics](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Head-Unit#check-usb-debugging) for the installation, you can now restore its original setting.

If you only want USB, you’re done.

## Go wireless

After the first USB setup, **start with a fresh Bluetooth pairing**, even if the phone was already paired before you installed Hackura. Hackura users report the best results with the sequence below. Keep the car parked and unplug the USB cable.

1. **Remove the phone from the car.** In **Settings → Connections → Bluetooth**, select your phone, then **Options → Delete Device → Delete**. Confirm the phone name before deleting.
2. **Forget the car on the phone.** Under **Settings → Connected devices**, open the car’s Bluetooth settings and choose **Forget** or **Unpair**. If either side has no saved entry, skip just that deletion.
3. **Power both off and back on.** Shut down the phone and turn the car fully off. Wait for the head unit to shut down. Turn the car and phone back on and wait for both to finish starting before pairing.
4. **Pair again.** Turn on Bluetooth and Wi-Fi on the phone. In the car, choose **Settings → Connections → Bluetooth → + Connect New Device**. On the phone, choose **Pair new device** and select the car. Confirm the matching codes on both screens and wait for **Connected**.

See the [illustrated unpairing and re-pairing steps](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting#1-remove-the-phone-from-the-car) if you need help finding these menus. Leave Hackura’s **Clear main phone** and **Reset all** controls alone.

![Bluetooth device list with Connect New Device above the paired Pixel 8 Pro](images/bluetooth/paired-phones-and-connect-new-device.png)

<details>
<summary>Check Bluetooth and the phone’s connection options</summary>

![Bluetooth set to On under Connections](images/bluetooth/connections-bluetooth-enabled.png)

Select the paired phone to review its functions. The example shows **Audio** and **Phone** selected. If you change either selection, choose **Apply Changes**.

![Bluetooth options for the phone with Audio and Phone selected](images/bluetooth/phone-audio-and-call-options.png)

</details>

### Test the new pairing

1. Confirm that [factory Android Auto](#disable-factory-android-auto) still shows **Disable** for this phone. Keep Bluetooth on.
2. In **Hackura → Phone & devices**, select **USB + Wireless** or **Wireless only** for the main phone.
3. Press **Back**. On the main Hackura settings screen, set **Wireless Android Auto** to **ON**. The example shows **ready**, which means it’s waiting for a connection.

![Hackura settings showing Wireless Android Auto ON and ready in the top-left corner](images/settings/main-menu-wireless-ready.png)

4. Leave the USB cable unplugged. Confirm that Android Auto starts wirelessly and audio plays. If it stays on **ready**, confirm the Bluetooth connection and toggle **Wireless Android Auto** off and back on.

## Customize Hackura

Open the [settings guide](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings) to change [button shortcuts](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#buttons), review [phone modes](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#phones) or look up a [Developer option](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#developer).

## If something doesn’t work

| What you see | What to check |
| --- | --- |
| Factory Android Auto launches | Check **Disable** for this phone in the [factory device list](#disable-factory-android-auto). |
| Phone charges but never appears | Check the data cable, projection port and **CARPLAY** USB mode. Return to Home and reconnect the phone. |
| Hackura opens only when selected manually | Confirm the [main phone and connection mode](#choose-your-main-phone). |
| USB works but wireless doesn’t | [Check Bluetooth and re-pair your phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Bluetooth-Troubleshooting). |

---

[← Previous · Linux installation](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Linux-Setup#after-installation) &nbsp; · &nbsp; [Next · Hackura settings →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings)
