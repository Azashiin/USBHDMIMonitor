# USB HDMI Monitor 1.53.1 — public preview test guide

## Test capture delay and frame rates

See the [French frame-rate and latency guide](docs/LATENCY_FR.md). Compare 1.53.0 and 1.53.1 using identical settings, first with Smooth and then FSR. Record the adapter model and export diagnostics after reproduction. Capture frame rates are independent of upscaled display resolution.

## Test FSR 1 on the RTX 4060

In **Settings > Video**, enable **Allow GPU upscaling**, then select **FSR 1 - 4K** under **Upscaling engine**. Smooth remains the default. Use a **1080p50** input, a display set to 3840 × 2160 and fullscreen. In windowed mode, the FSR1 badge reports the computed height when the header has enough space; it is hidden in fullscreen.

Compare Smooth and FSR 1 in this same version with identical Picture/ICC settings and moderate sharpness. Check edges, small text and motion, then compare controller-to-screen delay with a repeatable action. Report whether recording/replay was active. Measurements from a different GPU do not predict RTX 4060 performance; no real HDMI measurement on that card is available yet.

Also test returning to windowed mode, moving between displays, **Show original picture**, and recovery after reconnecting the adapter. PNG/JPEG screenshots and Ctrl+C must retain input dimensions regardless of display size. Recordings and replays keep source dimensions. An ICC profile must still affect the preview with FSR enabled.

FSR 1 reconstructs pixels; it cannot recover all detail from a native 4K source. It may emphasize noise or aliasing and adds GPU work. See the [French FSR guide](docs/UPSCALING_FR.md).

## Compare display delay at 1080p50

Compare 1.52.1 and 1.52.2 using the same adapter, USB port, HDMI source, display, **1920 × 1080 at 50 Hz**, picture mode and ICC profiles. Note the frame rate actually reported by the app. The 1.52.2 queue optimizations apply automatically to all picture modes.

Try a repeatable controller action in windowed and fullscreen modes. Compare Standard, the current picture settings and **Show original picture** to isolate color-processing cost. Report whether the delay is constant, grows over time or occurs during recording/replay work. If possible, film the controller and display together to compare action-to-response frame counts.

Hardware-free tests check the GPU queue and rendering; they do not measure physical controller-to-screen latency.


## Without an adapter

Run the installer, then use the **Demo pattern** shortcut in the Start menu, or choose **Demo pattern** in the app. The shortcut launches the installed app with `--demo`. No capture device or audio endpoint is opened in demo mode.

Open **Picture** and try Standard, Cinema, Game, Dynamic and Custom. Brightness, contrast and color use 50 as the neutral value; sharpness uses 0. Try Warm, Neutral and Cool temperature. Each mode keeps its own settings; **Reset this mode** affects only the selected mode.

**Show original picture** temporarily bypasses all image adjustments and ICC. Scroll the inspector on shorter windows. Mode and temperature menus also accept arrow keys, Enter and Escape.

Under **Advanced**, gamma is neutral at 1.00; tint and RGB channels are neutral at 50. Optional ICC management accepts RGB ICC/ICM input/display profiles, defaults to an sRGB source and detects the current Windows display profile. It offers perceptual, relative colorimetric, saturation and absolute colorimetric intents. Wait for the ICC transform-ready state before taking a screenshot. Invalid or missing profiles are rejected.

These controls adjust the video image, not the physical display backlight. Game mode is a picture preset and does not change capture timing. The pipeline is 8-bit SDR; it does not implement HDR or measured calibration. Recordings and replays keep source colors. Screenshots are converted to sRGB, except when original comparison bypasses conversion.

## With a USB HDMI adapter

Run `USBHDMIMonitor.exe` normally or leave demo mode. The app scans devices and may automatically open the selected source. Select the correct adapter, resolution and frame rate.

1. Check picture and audio for at least 15 minutes, including fullscreen and windowed viewing.
2. Try a black frame, dark scenes, fast motion and a reference pattern from the HDMI source. Note black levels, smoothness and any audio delay.
3. Unplug/reconnect the adapter, power-cycle the HDMI source and change resolution. Check recovery without a freeze.
4. Save a PNG and copy an image with Ctrl+C. Open the saved file; also try JPEG from Settings.
5. Record an MP4 with audio and play it back. After at least 35 seconds, save two replays several seconds apart and check their durations and playback.
6. Try picture adjustments and a known ICC profile. With differently profiled displays, move the window between them and check the automatic destination profile.
7. Restart the app and confirm that per-mode values, profiles and rendering intent persist. Also test minimize-to-tray and restore.

## Shortcuts and storage

F2: screenshot. Ctrl+C: copy. F9: start/stop recording. F3: replay. F10: settings. F11: fullscreen. Esc: exit fullscreen. M: mute.

Settings: `%APPDATA%\USB HDMI Monitor`. Picture preferences: `USBHDMIMonitor.ini.color.ini`. Imported ICC paths refer to the original files, so keep those files in place. Logs: `%LOCALAPPDATA%\USB HDMI Monitor\Logs`. Export diagnostics from **Settings > Advanced** when needed.

## Validation

`VALIDATION_RESULTS.txt` lists 42 passing native checks plus release checks. They exercise synthetic media, picture-mode memory, migration, white balance, sharpness, GPU/WARP rendering, ICC conversion, Unicode paths and release metadata. Hardware capture, audio, USB reconnections and long sessions remain to be verified by testers.

For feedback, provide app version, adapter model, HDMI source, resolution/frame rate, Windows version and exact reproduction steps in the repository's issues. Review any diagnostic archive before sharing it.
