<p align="center">
  <img src="docs/logo.png" width="88" alt="ZIP's Mic Studio logo">
</p>

<h1 align="center">ZIP's Mic Studio</h1>

<p align="center">
  Reduce background noise, typing and speaker echo on Windows x64. Audio processing runs locally on your CPU.
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest/download/ZIPs-Mic-Studio-Setup.exe"><strong>Download Setup for Windows</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#audio-cleanup">Audio cleanup</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-Mic-Studio/issues">Report a problem</a>
</p>

<p align="center">
  <img src="docs/studio.png" width="48%" alt="Studio with microphone test, noise suppression slider and echo cancellation">
  <img src="docs/settings.png" width="48%" alt="Settings with Windows default input, startup and update controls">
</p>

## Getting started

1. Close any running copy of ZIP, including the tray icon. Download **ZIPs-Mic-Studio-Setup.exe** from the [latest release](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest) and run it. No separate .NET installation or NVIDIA GPU is required.
2. Choose your **physical microphone** in Studio. Click **Test microphone**, speak for five seconds, then compare **Play original** and **Play processed**. Use headphones during playback. Click **Done** to discard the test.
3. For a live Windows microphone, select **Set up virtual mic** if prompted. ZIP downloads the official [VB-CABLE](https://vb-audio.com/Cable/) package and checks its SHA-256 hash. Approve the driver installer, choose **Install Driver**, restart Windows and reopen ZIP. Skip this step if the driver is already detected.
4. Click **Start processing**. Check that the meter responds when you speak. For system-wide use, open **Settings** and choose **Set as default**. ZIP uses the virtual microphone automatically. Its Windows name is **Microphone (ZIP Mic Studio)** if renamed, or **CABLE Output** otherwise.

> [!IMPORTANT]
> Keep ZIP running and processing while it is your Windows input. Minimize it to the tray. Closing it stops the microphone signal. Use **Restore previous** in Settings before uninstalling if ZIP changed your Windows defaults.

## Audio cleanup

| Control | When to use it |
| --- | --- |
| **Noise suppression** | Start at 75%. Turn it up for background noise and keyboard clicks. Lower it if speech sounds unnatural. At 0%, both filters are bypassed. |
| **Echo cancellation** | Enable when your microphone picks up sound from speakers. It uses audio from your default playback device as a reference. Stop processing before changing this switch. |

Try the same phrase with and without typing when comparing settings. Results vary with microphone placement, room acoustics and keyboard volume.

## Settings and privacy

- **Set as default** changes Windows input for general audio and calls. Keep the physical microphone selected in Studio to avoid feedback.
- **Start with Windows** opens ZIP in the tray at sign-in. Start processing separately.
- **Automatic updates** checks GitHub for releases. ZIP asks before downloading an update and checks the installer digest before opening Setup.
- Microphone tests stay in memory. ZIP processes 48 kHz mono audio locally. Driver setup and update checks require internet access.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Meter stays flat | Check Windows microphone access for desktop apps. Stop processing, select the physical microphone and start again. |
| No processed sound | Confirm ZIP shows **Live** and Windows uses the ZIP virtual microphone. Check whether another program has selected a different input. |
| Virtual microphone missing | Restart after driver setup. Check that both VB-CABLE devices are enabled in Windows Sound settings. |
| Echo persists | Check that your speakers are the Windows default playback device. Restart processing after changing devices. |
| Speech sounds distorted | Lower noise suppression and avoid stacking multiple microphone filters. |

The installer is unsigned. Windows may show an unknown-publisher warning. Compare the SHA-256 checksum in the [release notes](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest) with the output of this PowerShell command in your download folder.

~~~powershell
Get-FileHash .\ZIPs-Mic-Studio-Setup.exe -Algorithm SHA256
~~~

To uninstall, open **Windows Settings → Apps → Installed apps**. VB-CABLE is a separate third-party driver with its own license and uninstaller.

When [reporting a problem](https://github.com/ZIPek3/ZIPs-Mic-Studio/issues), include the ZIP version, Windows version, microphone model and steps to reproduce. Remove private details from screenshots.

## License and affiliation

Copyright © 2026 ZIP. All rights reserved. Personal and business use is permitted under the [proprietary license](LICENSE). Third-party components retain their own licenses. See Notices.txt in the installation folder.

This project is independent and unaffiliated with NVIDIA or VB-Audio.
