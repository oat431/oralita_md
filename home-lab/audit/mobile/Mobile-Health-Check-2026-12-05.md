---
title: "Mobile Health Check (2026-12-05)"
created: 2026-12-05
updated: 2026-12-05
tags:
  - android
  - mobile
  - health-check
  - audit
---

# Mobile Health Check (2026-12-05)

> **Device:** Xiaomi Redmi Note 14 Pro+ 5G (`24115RA8EG`, `amethyst_global`), Android 16, HyperOS `OS3.0.305.0.WOPMIDC`
> **Method:** read-only ADB telemetry over wireless (`10.130.18.67:5555`) — dumpsys/getprop/df only. Privacy boundary respected: no call logs, SMS, or personal content providers.

## Vitals — all healthy 🟢

| System | Reading | Verdict |
|---|---|---|
| Battery health | `health: 2` (GOOD), Li-poly, 44% @ 3820 mV | 🟢 |
| Thermal | Thermal Status 0 — no throttling | 🟢 |
| Memory | 11.6 GB total, 4.3 GB available | 🟢 |
| Storage | 129 GB used / 336 GB free (72% free) | 🟢 |
| Stability | No FATAL exceptions / ANRs in log buffer | 🟢 |
| Uptime | 1 d 8 h 25 m, no crash reboots | 🟢 |
| Encryption | File-based encryption ON | 🟢 |
| Verified boot | `green` (bootloader verified — locked-bootloader policy intact) | 🟢 |
| Screen lock | Enabled | 🟢 |

## Findings 🟡

| Finding | Reading | Advice |
|---|---|---|
| Security patch age | `2026-09-01` (~3 months old at check time) | Check Settings → About phone → updates |
| Unknown sources | `install_non_market_apps: 1` (sideloading allowed) | Review if not intentional |
| CPU 53–57 °C / battery 40 °C, load 5.36 | Elevated under session load (hotspot + UAPP + MX1 power draw + ADB automation) | Not chronic; settles when session ends |
| App cache 32.5 GB | Reclaimable | Only matters if storage gets tight (336 GB free today) |
| Battery drain 55% → 44% in session | MX1 draws power from the phone + hotspot + screen (per [[../audio/setup/04-Redmi-UAPP-MX1-Setup]]) | Unplug DAC when not listening |

## Explainers
- "Wi-Fi is disabled" in dumps is expected: the phone is the hotspot **host** (client radio off, hotspot on `wlan2`). Not a fault.
- ADB debugging was ON for the session; closing procedure lives in [[Manual-Closing-Debugging]].

## Verdict
**Excellent shape.** Battery, storage, memory, thermal, stability, and boot integrity all green. The USB audio path remained unprocessed (`usb_device=none`) throughout — no thermal or system condition interferes with the listening chain.

## Related
[[Manual-Closing-Debugging]] · [[UAPP-Settings-Audit-2026-12-05]] · [[ADB-Audio-Audit-Findings-2026-09-04]] · [[Mobile-Device-Checklist]]
