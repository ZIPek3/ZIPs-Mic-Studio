<p align="center">
  <img src="docs/logo.png" width="88" alt="ZIP's Mic Studio logo">
</p>

<h1 align="center">ZIP's Mic Studio</h1>

<p align="center">
  Reduce background noise and route your microphone to Discord, OBS and other Windows x64 apps.
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest"><strong>Download Setup for Windows</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#audio-routing">Audio routing</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-Mic-Studio/issues">Report a problem</a>
</p>

<p align="center">
  <img src="docs/setup.png" width="44%" alt="First launch with virtual microphone setup">
  <img src="docs/studio.png" width="44%" alt="ZIP's Mic Studio ready to process audio">
</p>

## Getting started

Download the **Setup EXE** from the [latest release](https://github.com/ZIPek3/ZIPs-Mic-Studio/releases/latest). Windows may display an unknown-publisher warning because the installer is unsigned. Compare its SHA-256 checksum with the release notes before installing.

1. Run Setup and launch **ZIP's Mic Studio**.
2. If you see **Set up virtual mic**, click it. ZIP downloads the official VB-CABLE package, checks its SHA-256 hash and opens the driver installer with your approval. Choose **Install Driver** and restart Windows. Skip this step if ZIP already detects CABLE Input.
3. Open ZIP and choose your physical microphone. Leave **Output** on **CABLE Input**.
4. Click **Start processing** and speak. Check that the purple meter responds.
5. Accept the optional Windows microphone rename to use **Microphone (ZIP Mic Studio)**, or keep **CABLE Output**. Choose the name shown below the meter as the microphone in your chat or streaming app. Test your voice before joining a call. Keep ZIP running while you use it.

> [!IMPORTANT]
> Virtual microphone setup requires internet access, administrator approval and a restart. No separate manual download is needed. [VB-CABLE](https://vb-audio.com/Cable/) is third-party donationware with its own licensing terms. ZIP processes audio locally on your CPU without an NVIDIA GPU.

## Audio routing

| App | Where to select the microphone shown in ZIP |
| --- | --- |
| Discord | User Settings → Voice & Video → Input Device |
| OBS Studio | Sources → Audio Input Capture → Device |
| Other voice apps | Microphone or audio input settings |

The optional rename applies across Windows. Stop processing and open the **Output** menu to restore the original device name before uninstalling if desired.

Keep headphones or speakers selected for playback. Selecting the same cable for capture and playback in ZIP creates a feedback loop. Stop processing before switching devices.

## Voice controls

- **Noise suppression** blends cleaned audio with the original. Start at 75% and reduce it if speech sounds unnatural.
- **Voice gate** quiets gaps between phrases. Switch it off if soft words get cut off.
- **Output level** shows the processed signal. Minimize ZIP to keep it running. Closing the window stops audio.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Setup cannot download the driver | Check your connection and install the latest ZIP release. ZIP rejects changed packages. |
| Cable missing after installation | Restart Windows, reopen ZIP and check that both cable endpoints are enabled in Windows Sound settings. |
| Meter stays flat | Check microphone permissions for desktop apps, select the physical mic and try disabling Voice gate. |
| Meter moves but nobody hears you | Choose the input shown below the ZIP meter in the receiving app. Check mute and input volume. |
| Speech sounds distorted | Try disabling additional noise suppression in the receiving app and lower ZIP suppression. |

When [reporting a problem](https://github.com/ZIPek3/ZIPs-Mic-Studio/issues), include your ZIP version, Windows version, selected devices and steps to reproduce. Remove personal details before sharing screenshots.

Uninstall ZIP through Windows Settings → Apps → Installed apps. VB-CABLE is managed separately so removing ZIP leaves other audio routes intact.

## License and affiliation

Copyright © 2026 ZIP. All rights reserved. Personal and business use is permitted under the [proprietary license](LICENSE). Third-party software remains subject to its own licenses.

This project is independent and unaffiliated with NVIDIA, VB-Audio, Discord or OBS.

