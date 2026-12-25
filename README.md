<img src="assets/hero.svg" width="100%" alt="Volfheim — Windows, networks and Android">

**English** &nbsp; · &nbsp; [Русский](README.ru.md)

I build and maintain Windows utilities in **Python and C#**. I also work on local networks and Android modules. Here are the projects I share, with source code and releases.

## [Binity](https://github.com/Volfheim/Binity)

[v3.4.2](https://github.com/Volfheim/Binity/releases/tag/v3.4.2) · Python · PyQt6 · Windows API · [Download&nbsp;↗](https://github.com/Volfheim/Binity/releases/latest)

Keep the Recycle Bin off your desktop and still see when it fills up. Binity switches between five tray icons as the contents change. Hover to see the size or double-click to open the bin.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/binity-light.png">
  <img src="assets/binity.png" width="100%" alt="Binity 3.4.2 tray menu, settings, confirmation and About windows">
</picture>

Binity checks the bin in the background. If you start an update while the bin is emptying, installation waits for cleanup to finish.

## [V-Link](https://github.com/Volfheim/V-Link)

[v2.4.10](https://github.com/Volfheim/V-Link/releases/tag/v2.4.10) · Python · PyQt6 · aiohttp · [Download&nbsp;↗](https://github.com/Volfheim/V-Link/releases/latest)

Drag a project folder to another Windows PC and keep its directory structure intact. To send photos from a phone or pick up a document, scan the QR code and use the browser.

<img src="assets/v-link.png" width="100%" alt="V-Link on Windows beside its mobile file browser, using sample devices and files">

<sub>Windows and mobile browser views with sample devices, files and transfer progress. Some desktop controls still use Russian in English mode.</sub>

## [Smart Audio Switcher](https://github.com/Volfheim/SmartAudioSwitcher)

[v3.1.3](https://github.com/Volfheim/SmartAudioSwitcher/releases/tag/v3.1.3) · C# · WPF · Core Audio · [Download&nbsp;↗](https://github.com/Volfheim/SmartAudioSwitcher/releases/latest)

Headphones for calls, speakers for films. Assign a shortcut to each output or let the active app choose the device. A separate hotkey mutes the microphone.

<details>
<summary>See the device list, shortcuts and app rules · Russian interface</summary>

![Smart Audio Switcher with example devices and shortcuts](assets/smart-audio-switcher.png)

</details>

## Networks and Android

### [Overseer Network](https://github.com/Volfheim/OverseerNetwork)

A local dashboard puts SSH hosts on a 3D globe. Check CPU and memory usage, then review the plan before restarting a service.

<details>
<summary>See the globe with 18 simulated hosts</summary>

![Overseer Network globe with simulated hosts](assets/overseer.gif)

</details>

### Magisk modules

- **[VPN To Hotspot](https://github.com/Volfheim/vpn-to-hotspot)** · [v1.5](https://github.com/Volfheim/vpn-to-hotspot/releases/tag/v1.5) routes tethered IPv4 traffic through an Android VPN. USB tethering has been tested. Wi-Fi still needs an end-to-end check on a physical client.
- **[AI Unlock](https://github.com/Volfheim/AI_Unlock)** · [v4.5](https://github.com/Volfheim/AI_Unlock/releases/tag/v4.5) updates a `hosts` file for AI services and ad blocking on demand. It validates the data and keeps a backup.

## Open source contribution

For [imperative-dots](https://github.com/ilyamiro/imperative-dots) I proposed language switching and Russian localization for the Quickshell desktop, including dates and notifications.

[PR #66](https://github.com/ilyamiro/imperative-dots/pull/66) remains open and unmerged. The upstream repository is archived. [My fork ↗](https://github.com/Volfheim/imperative-dots)

---

Found a bug? Open an issue in the project with the app version and steps to reproduce it.
