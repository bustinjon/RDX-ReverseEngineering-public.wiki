# Wireless Android Auto won’t connect

[Post-install setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup) › **Bluetooth troubleshooting**

Use this guide if Hackura works over USB but stays on **ready** when you unplug the cable, or if the car no longer reconnects to your phone over Bluetooth. Hackura uses Bluetooth to start the wireless connection.

Park the car and unplug your phone. If you’ve never connected it by USB, complete [first-time phone setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#choose-your-main-phone) first.

**Just installed Hackura?** After your first USB connection, [start with a fresh pairing](#1-remove-the-phone-from-the-car). Users report the best results when they remove both saved entries, power the phone and car off and back on, then pair again. If wireless previously worked, try the quick checks below first.

## Before you delete a pairing

1. On the phone, turn on Bluetooth and Wi-Fi. Google also recommends keeping location services on during [wireless Android Auto setup](https://support.google.com/androidauto/answer/6348029?hl=en).
2. In **Hackura → Phone & devices**, check that the intended phone shows **USB + Wireless** or **Wireless only**. If the mode is correct, leave the row alone. Each press changes it.
3. In **Hackura settings**, switch **Wireless Android Auto** off and back on. If wireless projection starts, you’re done.
4. In the car, open **Settings → Connections → Bluetooth**. Confirm Bluetooth is **On** and try connecting your phone. If another phone connects first, temporarily turn off Bluetooth on that phone.

![Bluetooth switched on in the car’s Connections menu](images/bluetooth/connections-bluetooth-enabled.png)

If the phone won’t reconnect or Hackura still waits on **ready**, remove the saved pairing on **both** sides and pair again. Keep **Clear main phone** and **Reset all** untouched. Those controls change Hackura settings, not the car’s Bluetooth pairing.

## 1. Remove the phone from the car

On the car’s **Bluetooth** screen, select the saved phone you want to reconnect. The example uses a **Pixel 8 Pro**. If your phone isn’t listed, [skip to the phone](#2-forget-the-car-on-your-phone).

![Bluetooth saved devices with Pixel 8 Pro highlighted below Connect New Device](images/bluetooth/paired-phones-and-connect-new-device.png)

On the screen with the phone’s name at the top left, select **Options** in the upper-right corner.

![The selected phone’s Audio and Phone settings with Options highlighted at the top right](images/bluetooth/phone-audio-and-call-options.png)

Select **Delete Device**.

![Delete Device highlighted in the Options menu](images/bluetooth/delete-device-menu.png)

Check the phone name in the confirmation message. Select **Delete** if it matches. Otherwise, choose **Cancel** and select the correct phone. Return to the saved devices list and confirm the entry is gone.

![Delete Device prompt asking whether to delete Pixel 8 Pro from Bluetooth Saved Devices, with Cancel and Delete buttons](images/bluetooth/confirm-device-removal.png)

## 2. Forget the car on your phone

1. On Android, open **Settings → Connected devices**. If needed, open **Bluetooth** or **Saved devices**.
2. Find the car’s Bluetooth name and tap the settings icon beside it.
3. Tap **Forget** and confirm **Forget device**. If the car is already absent, continue to the power cycle.

Some phones call this **Unpair**. For other menu layouts, see [Google’s Bluetooth troubleshooting guide](https://support.google.com/android/answer/9769184?hl=en).

## 3. Power cycle the phone and car

Keep the USB cable unplugged. Power the phone off and turn the car fully off. Wait for the head unit to shut down. Turn the car and phone back on, then wait until the Home screen appears and the phone finishes starting. Turn Bluetooth and Wi-Fi back on if needed.

## 4. Pair again

1. **On the car**, return to **Settings → Connections → Bluetooth** and select **+ Connect New Device** at the top of the list.
2. **On the phone**, open **Connected devices → Pair new device** and select the car’s Bluetooth name. If the car instead displays a list of phones, select yours there.
3. Compare the pairing codes on both screens. Confirm on both devices only if the codes match. Review any optional contacts or call history requests.
4. Check that the phone reports **Connected**. On the car, select the phone and check **Audio** and **Phone**. If you changed either setting, select **Apply Changes**.

**Checkpoint:** A saved entry alone doesn’t confirm an active connection. If Bluetooth still won’t connect, restart the phone and the car’s infotainment system before trying again. Leave Hackura’s wireless settings alone until Bluetooth connects.

## 5. Test wireless projection

- In the car’s **Settings → Connections → Android Auto**, check that the phone still shows [Disable](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto). Keep Bluetooth on.
- In Hackura, confirm the [phone’s connection mode](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#phones) still allows wireless use. Set **Wireless Android Auto** to **ON**.
- Leave the USB cable unplugged. Confirm that full-screen Android Auto opens and audio plays. On the next start, check that it reconnects without a cable.

## If it still doesn’t work

| Symptom | Next check |
| --- | --- |
| Car or phone doesn’t appear during pairing | Keep both pairing screens open, refresh the list and check that another phone hasn’t connected. |
| Bluetooth connects but Hackura stays on **ready** | Switch wireless off and on once with Bluetooth connected. If needed, choose **USB + Wireless**, reconnect over USB, confirm the main phone and retry without the cable. |
| Factory Android Auto opens | Recheck the [factory setting for that phone](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#disable-factory-android-auto). |
| Projection starts but audio breaks up | Pairing succeeded. See [Wireless and audio](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings#wireless-and-audio) before deleting the pairing again. |

If the issue persists, note the phone model, Android version, Hackura version, whether USB works and the last status you saw. Use **Developer → Save logs** soon after the problem occurs. Review logs for personal details before sharing them.

[Back to wireless setup](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Post-Install-Setup#go-wireless)

---

[← Previous · Hackura settings](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Hackura-Settings) &nbsp; · &nbsp; [Next · Optional photo checklist →](https://github.com/bustinjon/RDX-ReverseEngineering-public/wiki/Photo-Checklist)
