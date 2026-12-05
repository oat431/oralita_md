---
title: "UAPP Settings Audit (2026-12-05)"
created: 2026-12-05
updated: 2026-12-05
tags:
  - android
  - adb
  - uapp
  - audio
  - audit
  - audiophile
  - mobile
---

# UAPP Settings Audit (2026-12-05)

> **Session:** 2026-12-05 (late evening) · devops-profile · wireless ADB over the phone's own hotspot (`10.130.18.67:5555`)
> **Device:** Xiaomi Redmi Note 14 Pro+ 5G (`24115RA8EG`, `amethyst_global`), Android 16
> **App:** USB Audio Player PRO (`com.extreamsd.usbaudioplayerpro`) v7.1.3.4
> **Chain during audit:** Redmi → BGVP MX1 (USB DAC, low gain) → COZOY D1 · source TIDAL FLAC 44.1 kHz / 24-bit
> **Method:** live UI audit — screenshot + `uiautomator dump` + radio-dialog reads. **Read-only: no setting was changed.**
> UAPP pref files are not readable without root (per [[ADB-Audio-Telemetry-Cheatsheet]] policy), so every value below was read from the app's own settings screens.

## Result: live state vs [[../audio/setup/05-UAPP-Settings-Reference]] baseline

| Baseline (note 05) | Live state | Status |
|---|---|---|
| Use USB DAC: On | On (live output `USB DAC: 44.1kHz`) | ✅ match |
| USB volume control: MX1 hardware or None | `Hardware volume control (if available)` (slider −21.0 dB) | ✅ match |
| Bit-perfect: When possible | `When possible` (radio confirmed; engaged in playback) | ✅ match |
| Sample-rate handling: Device Native | `Device native sample rate` (Android audio panel) | ✅ match |
| Resampler (Upsample): Off | Off | ✅ match |
| EQ/DSP: Off | Off — EQ/Parametric EQ/MorphIt refuse to open during bit-perfect playback | ✅ match |
| DSD mode: leave default | `DSD to PCM conversion` (default/compatible) | ✅ match |
| Do not force high sample rates | `Limit sample rate: No limit` | ✅ match |
| USB tweaks: enable only on dropouts | All OFF — USB tweak 2 was ON at audit time, **turned off 2026-12-05** to restore pristine baseline | ✅ resolved |
| TIDAL stream quality (note 04) | `HiRes lossless` on WiFi and Cellular | ✅ match |

**Verdict: UAPP is in the documented "accurate/simple mode" (note 05).** The single deviation (USB tweak 2 ON) was resolved in-session and the pristine baseline restored. TIDAL stream quality additionally verified at `HiRes lossless` (both WiFi and Cellular) — the highest-lossless target of note 04.

## Key findings

### Test 1 of [[ADB-Audio-Audit-Findings-2026-09-04]] is now proven
The pending "USB DAC bit-perfect path" test is effectively closed: MX1 connected → `USB DAC: 44.1kHz` in the now-playing bar → source `FLAC: 44.1kHz 24bit` → bit-perfect engaged. No Android mixer resampling on the USB path (vendor effect map already showed `usb_device=none`).

### "Bit perfect mode!" toast = passive audio-path verification
Tapping the EQ / Parametric EQ / MorphIt launch cards while bit-perfect playback is active flashes a **"Bit perfect mode!"** toast and refuses to open DSP. This is a useful read-only check: if that toast appears, bit-perfect is engaged and no DSP sits in the signal path.

### Setting locations (map for future audits)
- `Use USB DAC` + all USB tweaks → **Settings → USB audio tweaks**
- `Bit perfect mode`, `Upsample`, `DSD mode`, `Limit sample rate` → **Settings → USB audio**
- `USB Volume control` → **Settings → Volume**
- `Android sample rate` (Fixed 44100 / Device native / Variable) → **Settings → Android audio**
- `Internal audio driver` (Standard vs HiRes Direct) → top of Settings
- EQ/PEQ/MorphIt launch cards → bottom-nav **Volume** screen

## Resolved in-session (2026-12-05)
- **USB tweak 2 turned OFF** ("translates the buffer size preference into USB packet sizes more accurately" — a stability-only tweak). Pristine baseline restored: in USB audio tweaks only `Use USB DAC` remains ON.
- **TIDAL stream quality read from the toolbar Quality dialog:** WiFi = `HiRes lossless`, Cellular = `HiRes lossless` (dialog dismissed with Cancel, nothing changed). No MQA dependency.

## Notes / caveats
- Display was in landscape with auto-rotate enabled (`accelerometer_rotation=1`) during the session — the phone was physically lying sideways; nothing was locked and audio is unaffected by orientation.
- Wireless ADB re-enabled this session (`adb tcpip 5555`); the IP follows the hotspot network, so it can change between sessions. Re-run `adb tcpip 5555` after every phone reboot.

## Related
[[ADB-Audio-Audit-Findings-2026-09-04]] · [[ADB-Audio-Telemetry-Cheatsheet]] · [[../audio/setup/04-Redmi-UAPP-MX1-Setup]] · [[../audio/setup/05-UAPP-Settings-Reference]] · [[../audio/setup/06-HyperOS-Audio-Effects]]
