<p align="center">
  <img src="docs/logo.png" width="88" alt="ZIP's Mic Studio logo">
</p>

<h1 align="center">ZIP's Mic Studio</h1>

<p align="center">
  Reduce keyboard clicks, claps, background chatter and speaker echo on Windows x64. Audio processing runs locally on your CPU.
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

## What's new in [v2.5.9](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/tag/v2.5.9)

- **Clearer speech.** ZIP keeps more of your original voice when the signal is clean and helps preserve consonants and vowels during sudden sounds.
- **Claps and typing.** ZIP uses nearby speech to soften short impacts while you talk.
- **Smoother playback.** A short audio reserve helps prevent crackling when audio arrives late.
- **Faster Settings.** Windows microphone checks run in the background so you can use the rest of the page immediately.

## Getting started

1. If ZIP is running, right-click its tray icon and choose **Exit** before upgrading. Download **ZIPs-Mic-Studio-Setup.exe** from the [latest release](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest) and run it. No separate .NET installation or NVIDIA GPU is required.
2. Choose your **physical microphone** in Studio. Click **Test microphone**, speak for five seconds, then compare **Play original** and **Play processed**. Use headphones during playback. Click **Done** to discard the test.
3. For a live Windows microphone, select **Set up virtual mic** if prompted. ZIP downloads the official [VB-CABLE](https://vb-audio.com/Cable/) package and checks its SHA-256 hash. Approve the driver installer, choose **Install Driver**, restart Windows and reopen ZIP. Skip this step if the driver is already detected.
4. Click **Start processing** and speak. ZIP remembers the physical microphone and automatically sets **Microphone (ZIP Mic Studio)** or **CABLE Output** as the Windows default input for apps and calls. Check that the meter responds.

> [!IMPORTANT]
> **Closing the window keeps the microphone active while processing.** Choose **Stop processing** to stop audio or **Exit** from the tray menu to quit ZIP. Both restore your previous Windows inputs when available.

## Automatic microphone switching

- **Start** switches Windows to ZIP while keeping the physical microphone as the audio source. You can also choose **Start & set default** in Settings.
- **Unplug and reconnect** the microphone and ZIP waits for the same device to return. Audio pauses until it reconnects.
- **Double-click the tray icon** to reopen Studio. Use the tray menu to start, stop or exit.
- **Stop & restore** switches back to your previous inputs. If the microphone is disconnected, reconnect it while ZIP is running so restoration can finish. ZIP preserves input changes you made manually in Windows.

## Audio cleanup

| Control | When to use it |
| --- | --- |
| **Noise suppression** | Start at 75%. Increase toward 100% for typing, claps and quieter background voices. Lower the slider if soft words sound clipped. At 0%, only echo cancellation can remain active. |
| **Echo cancellation** | Enable when your microphone picks up sound from speakers. It uses audio from your default playback device as a reference. Stop processing before changing this switch. |

**Try a five-second comparison.** Say a short phrase while typing, then pause and keep typing. Compare the original and processed recordings. Listen for the ends of words as well as the noise during the pause.

ZIP uses relative loudness to reduce background chatter. It cannot reliably separate equally loud speakers. Move the microphone closer to your mouth and away from other voices for better results.

## Settings and privacy

- **Windows default input** shows the virtual microphone name and its current status. Programs with a specific input selected may ignore Windows defaults.
- **Start with Windows** opens ZIP in the tray at sign-in and resumes processing if it was active when ZIP closed. Stop processing before exiting if you want to start idle.
- **Automatic updates** checks GitHub for releases. ZIP asks before downloading an update and checks the installer digest before opening Setup.
- Microphone tests stay in memory. ZIP processes 48 kHz mono audio locally. Driver setup and update checks require internet access.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Meter stays flat | Check Windows microphone access for desktop apps. Stop processing, select the physical microphone and start again. |
| No processed sound | Confirm ZIP shows **Live** and Windows uses the ZIP virtual microphone. Check whether another program has selected a different input. |
| Virtual microphone missing | Restart after driver setup. Check that both VB-CABLE devices are enabled in Windows Sound settings. |
| Echo persists | Check that your speakers are the Windows default playback device. Restart processing after changing devices. |
| Noise still comes through | Check that your app uses the ZIP microphone. If you hear the physical mic directly through headphones, check your microphone?s direct monitoring setting. |
| Speech sounds distorted | Lower noise suppression and avoid stacking multiple microphone filters. |

The installer is unsigned. Windows may show an unknown-publisher warning. Compare the SHA-256 checksum in the [release notes](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest) with the output of this PowerShell command in your download folder.

~~~powershell
Get-FileHash .\ZIPs-Mic-Studio-Setup.exe -Algorithm SHA256
~~~

Before uninstalling, reconnect your microphone and choose **Exit** from the tray menu. Then open **Windows Settings → Apps → Installed apps**. VB-CABLE is a separate third-party driver with its own license and uninstaller.

When [reporting a problem](https://github.com/ZIPek3/ZIPs-Mic-Studio/issues), include the ZIP version, Windows version, microphone model and steps to reproduce. Remove private details from screenshots.

## License and affiliation

Copyright © 2026 ZIP. All rights reserved. Personal and business use is permitted under the [proprietary license](LICENSE). Third-party components retain their own licenses. See Notices.txt in the installation folder.

This project is independent and unaffiliated with NVIDIA or VB-Audio.
