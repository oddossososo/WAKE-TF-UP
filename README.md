# Wake TF Up

A GitHub Pages multi-device alarm using PeerJS for peer-to-peer data connections.

## Deploy

1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then save.
4. Wait for GitHub Pages to publish the site.

## Connect devices

1. Open the published page on each device.
2. Use the same room code on every device (or share the URL with `?room=YOURCODE`).
3. Tap **Arm this device / connect** on each device. This user gesture unlocks that browser's audio.
4. Once connected, tap **Start alarm on all devices** from any connected device.
5. Tap **Stop alarm on all devices** from any connected device to stop it everywhere.

## Install and notifications

- On supported browsers, use the browser menu's **Install app** / **Add to Home Screen** option, or the site's **Install WAKE TF UP** button when it appears.
- Tap **Enable notifications** to request notification permission. Browser and device settings control notification sound and delivery.
- The service worker can display push notifications if a push service is connected later, but this repository does not include a push server or scheduled background alarm service. Installing the PWA does **not** guarantee an alarm after the app/browser is closed or the device is asleep.

## Important limitations

- This has no application server to host, but PeerJS uses its public signaling service to establish peer connections. A network that blocks PeerJS/WebRTC may prevent joining.
- Each device must be armed separately. Browsers do not allow a website to force audio playback without prior user interaction.
- Keep the page open and the device awake. Mobile operating systems may suspend background tabs, audio, or network connections.
- Output is intentionally volume-capped. It cannot override the device's hardware volume, silent mode, or accessibility settings.
- This is a convenience alarm, not an emergency alert system.