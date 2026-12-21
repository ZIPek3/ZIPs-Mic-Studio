# ZIP Mic Studio

Real-time microphone noise suppression for 64-bit Windows. ZIP Mic Studio uses RNNoise on your CPU. Audio stays on your computer. No NVIDIA GPU, account, or separate .NET installation required.

**[Download the Windows installer](https://github.com/ZIPek3/ZIP-s-Mic-App/releases/latest/download/ZIP-Mic-Studio-Setup.exe)**

## Getting started

1. Run ZIP-Mic-Studio-Setup.exe. The installer is unsigned, so Windows may show a warning. Verify the SHA-256 checksum on the release page before installing.
2. To use processed audio in other apps, install a virtual audio cable such as [VB-CABLE](https://vb-audio.com/Cable/) separately.
3. Open ZIP Mic Studio. Choose your physical microphone and select **CABLE Input** as the output.
4. Click **Start processing**. In Discord, OBS, or your meeting app, select **CABLE Output** as the microphone.
5. Keep ZIP Mic Studio running. Minimize it to hide the window. Closing it stops processing.

## Tuning

- **Noise suppression** blends filtered audio with the original signal. Start at 75% and adjust while listening through headphones.
- **Voice gate** reduces sound between phrases. Turn it off if quiet words disappear.
- **Output level** shows the processed signal. If the meter stays flat, check Windows microphone permissions and the selected input.

Stop processing before changing devices. Avoid routing output to speakers near the microphone to prevent feedback. The app uses 48 kHz mono audio.

## Uninstall

Open Windows Settings > Apps > Installed apps, select ZIP Mic Studio and choose Uninstall. Virtual cable drivers are managed separately.

## License

Free to use under the [end user license](LICENSE). This repository distributes compiled releases only. Third-party licenses are included in Notices.txt in the installation folder.
