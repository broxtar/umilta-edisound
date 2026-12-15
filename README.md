# Edisound EQ

Web equalizer for the **Edisound** USB DAC, by **Umilta**.

This page connects to the Edisound over **Bluetooth** and lets you tune its 10-band parametric equalizer from your phone or computer. Settings are stored on the Edisound itself, so they stay in place whatever device it is plugged into.

**Open it:** `https://<your-username>.github.io/<this-repository>/`

## What you can do
- Turn the EQ on or off (off = bit-perfect playback)
- Adjust 10 bands: peak, low shelf, high shelf, low-pass and high-pass, with frequency, gain and Q
- Set the preamp by hand, or let **auto** lower it by your biggest boost so nothing clips
- Save up to 8 presets on the Edisound
- Paste an [AutoEQ](https://autoeq.app) `ParametricEQ.txt` for your headphones or IEMs
- See the sample rate and device diagnostics

## Requirements
| Device | Browser |
| --- | --- |
| Android | Chrome |
| Mac, Windows, Linux | Chrome or Edge |
| iPhone, iPad | [Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) (Safari has no Web Bluetooth) |

Firefox and Safari do not support Web Bluetooth.

## How to connect
1. Plug the Edisound into your phone or computer.
2. Hold the button on the Edisound until the LED turns **solid blue** (about 3 seconds), then let go. Bluetooth is now on.
3. Open this page and tap **Connect**.
4. Pick **Edisound** in the list and tap **Pair**.
5. Changes apply instantly and are saved on the Edisound.

The first time on Android, allow the **Nearby devices** permission. On older Android versions, Location must also be on for Bluetooth scanning.

Bluetooth on the Edisound turns itself off 10 minutes after the page disconnects. Press the button once, or tap **Turn Bluetooth off** on the page, to turn it off sooner.

## Add it to your home screen
In Chrome on Android, open the page, tap **⋮ → Add to Home screen**. The Edisound EQ then opens like an app.

## LED guide
| LED | Meaning |
| --- | --- |
| Blue, blinking fast | Button held: keep holding |
| Blue | Bluetooth on |
| Purple | Wi-Fi on (hold the button 8 s) |
| Green / dim green | Playing / connected, nothing playing |
| Red | Powered, not connected to a phone or computer |

## Without Bluetooth: Wi-Fi
Hold the button for **8 seconds** until the LED turns **purple**, join the Wi-Fi network **Edisound** (password `dac12345`) and open `http://192.168.4.1`. The Edisound serves the same page itself.

## Troubleshooting
| Problem | Fix |
| --- | --- |
| "This browser can't use Bluetooth" | Use Chrome (Android, Mac, Windows) or Bluefy (iPhone) |
| Edisound is not in the list | Hold the button until the LED is solid blue, then tap Connect again |
| Connected, then "Disconnected" | Bluetooth turned off (button press or 10-minute timeout): hold the button 3 s and tap Reconnect |
| Android finds nothing | Allow Nearby devices for Chrome; turn Location on |

## Privacy
The page runs entirely in your browser. It talks only to the Edisound over Bluetooth and sends nothing to any server.

## Updating this page
Replace `index.html` in this repository with the new version and commit. GitHub Pages updates within a minute; reload the page (or reopen the home-screen icon) to get it.

## Technical notes
- BLE GATT service `7e1a0001-3c4f-4b2a-9d55-5d0e8a1b2c3d`
  - RX `7e1a0002-…` (write): request `METHOD path` + newline + JSON body
  - TX `7e1a0003-…` (notify): response `code` + newline + JSON
  - Both directions are split into packets; the first byte is a flag (bit 0 = first packet, bit 1 = last packet)
- API (same as over Wi-Fi): `GET /api/state`, `POST /api/eq`, `POST /api/preset`, `POST /api/radio_off`
- The page detects how it was opened: from `192.168.4.1` it uses Wi-Fi (HTTP), anywhere else it uses Bluetooth.

---
Edisound · by Umilta
