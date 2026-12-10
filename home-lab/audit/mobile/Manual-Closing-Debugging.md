---
title: "Manual: Closing ADB Debugging (and reopening next session)"
created: 2026-12-05
updated: 2026-12-05
tags:
  - android
  - adb
  - mobile
  - security
  - runbook
  - manual
---

# Manual: Closing ADB Debugging

> Standing procedure for manually closing a phone-debugging session on the Redmi Note 14 Pro+ (or any Android device). Used after phone automation / audit sessions (see [[UAPP-Settings-Audit-2026-12-05]], [[ADB-Audio-Telemetry-Cheatsheet]]).
> **Security toggles are the user's manual boundary** — the steps below are performed by hand on the phone by design.

## Why close it
While USB debugging is ON, the phone exposes an ADB surface (and, after `adb tcpip 5555`, a **network-reachable** one on port 5555). That is the intent during a session and unnecessary between sessions. Closing it restores the phone's normal attack surface.

## What closes what

| Action | Effect |
|---|---|
| `adb usb` (from PC) | adbd stops listening on TCP 5555 — kills wireless ADB only |
| `adb disconnect <ip>:5555` (from PC) | Clears the PC-side connection entry |
| **USB debugging OFF** (phone, manual) | Kills ALL ADB (USB + wireless) — the real switch |
| Developer options OFF (phone, manual) | Removes the whole developer surface incl. the toggle |
| Phone reboot | Clears adbd TCP mode and any session residue |

## Manual close — step by step (phone, by hand)

1. **Settings → Developer options → toggle `USB debugging` OFF.**
   Expect: any active `adb devices` entry on the PC drops immediately.
2. **Optional hardening:** toggle **Developer options** itself OFF at the top of the page. (It can be re-enabled anytime: Settings → About phone → tap Build number 7×.)
3. **Optional paranoia:** reboot the phone — clears TCP-mode adbd state and anything transient.
4. **Verify from the PC:** `adb devices` → empty list.

## PC-side cleanup (safe to automate, run before/after step 1)

```bash
adb usb                      # stop the TCP listener (wireless ADB off)
adb disconnect 10.130.18.67:5555   # drop the saved connection
adb devices                  # expect: empty
```

Note: `adb usb` needs the device reachable (wireless link works for this). If the link is already gone, step 1 on the phone achieves the same.

## Reopening next session

1. Phone → Developer options → **USB debugging ON** (re-enable Developer options first if it was switched off).
2. Plug USB cable → approve the RSA fingerprint dialog if it appears ("Always allow from this computer").
3. `adb devices -l` → must show state `device`.
4. Wireless handover (frees the USB-C port for the BGVP MX1):
   ```bash
   adb tcpip 5555
   adb shell ip route        # find the phone's IP on the current network
   adb connect <phone-ip>:5555
   ```
   Unplug the cable; USB-C is now free for the DAC.
5. **Reset rule:** every phone reboot forgets TCP mode — re-run `adb tcpip 5555` (one USB connect) after reboot.

## Session conventions
- One session = one scoped task/app, then close (blast-radius rule: 2FA + banking + email live on this device).
- Never automate into banking / authenticator / payment / password apps; credentials are typed by the user only.
- Sensitive toggles (this manual's steps) stay the user's hand: passwords, keys, firewall, and security switches are never automated.

## Related
[[ADB-Audio-Telemetry-Cheatsheet]] · [[ADB-Audio-Audit-Findings-2026-09-04]] · [[UAPP-Settings-Audit-2026-12-05]] · [[Mobile-Health-Check-2026-12-05]] · [[Mobile-Device-Checklist]]
