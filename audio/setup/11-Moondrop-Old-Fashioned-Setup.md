---
title: Moondrop Old Fashioned Setup
created: 2026-12-26
updated: 2026-12-26
source_checked: 2026-12-26
tags:
  - audio
  - moondrop
  - headphones
  - on-ear
  - open-back
  - bgvp-mx1
---

# Moondrop Old Fashioned Setup

## Quick verdict

A very light, open-back, on-ear headphone with forward, natural vocals and little deep bass. The BGVP MX1 drives it with a lot to spare, so nothing else needs to be bought. The free improvements are where the cups sit on the ear, then EQ.

```text
Redmi Note 14 Pro+ 5G (UAPP) / Windows PC
  → USB-C digital audio
  → BGVP MX1 DAC/amplifier, low gain
  → 4.4 mm balanced output
  → Moondrop Old Fashioned 4.4 mm cable (direct, 0.78 mm 2-pin)
  → Moondrop Old Fashioned
```

> ✅ **Current cable (2026-12-26):** the Moondrop Old Fashioned 4.4 mm cable, plugged straight into the cups. It was on the COZOY D1 before; the D1 now uses the Moondrop 3.5 mm cable. No adapter in the chain.
>
> ⚠️ Never use the 3.5 mm cable with a 3.5-to-4.4 mm adapter on the MX1's 4.4 mm output. See Step 1.

Role in the collection:

| Situation | Use |
|---|---|
| Quiet room, vocals, acoustic, podcasts, long sessions | Moondrop Old Fashioned (this note) |
| Desk listening with full bass or real isolation | COZOY D1 ([[01-Windows-IEM-Listening-Setup]]) |
| Noisy commute | [[07-Sony-WH1000XM5-Setup\|Sony WH-1000XM5]] or [[09-Xiaomi-Buds-5-Pro-Setup\|Xiaomi Buds 5 Pro]] |
| Calls, no battery | [[10-Sony-IER-EX15C-Setup\|Sony IER-EX15C]] |

It blocks no outside noise, and people nearby can hear the music. Not for the BTS, the office or a shared bedroom.

## Published specifications

| Spec | Value | What it means here |
|---|---|---|
| Model | MD-HP-032 | |
| Type | Open-back, on-ear | Airy sound, no isolation, light bass |
| Driver | 40 mm dynamic, three-layer composite diaphragm | Not a quality score by itself |
| Impedance | 32 Ω ±15% at 1 kHz | Easy load for the MX1 |
| Sensitivity | 109 dB/Vrms at 1 kHz, about 94 dB/mW (converted) | Easy to drive, but needs more volume than the D1 |
| Distortion (THD) | ≤0.2% at 94 dB, 1 kHz | Inaudible at normal level |
| Headphone connector | 0.78 mm 2-pin, one plug per ear | Same size as many IEM cables, including the D1's |
| Supplied plug | 3.5 mm stereo | See Step 1 |
| In the box | Headphone, cable, manual, certificate | No case, no spare pads |

Source: Moondrop's product page. These are the maker's figures, not independent measurements.

## Step 1: Which cable, which output?

| What you have | MX1 output | Verdict |
|---|---|---|
| Moondrop's 4.4 mm version or its own 4.4 mm cable | 4.4 mm | ✅ Correct. **In use now** |
| Another 4.4 mm to 0.78 mm 2-pin cable | 4.4 mm | ✅ Correct type. Do the polarity test in Step 2 |
| Stock 3.5 mm cable, no adapter | 3.5 mm | ✅ Correct, and loud enough |
| Stock 3.5 mm cable **plus 3.5-to-4.4 mm adapter** | 4.4 mm | ❌ Stop. Use the 3.5 mm output |

**Why the adapter is a problem:** the stock plug joins the left and right return wires into one shared ground. The MX1's 4.4 mm output drives those two wires separately. Joining them can short two amplifier outputs together and damage the MX1.

This headphone can use a balanced output properly because each ear has its own two-wire connection. The XM5 can't, because it has a single 3.5 mm input ([[08-4.4mm-Balanced-Audio]]).

**Is 4.4 mm better?** It gives more maximum power, which this headphone doesn't need. At the same loudness, don't expect a different sound. Use whichever correct cable is more convenient.

## Step 2: Polarity test (once per headphone after swapping cables)

Some owners report that the left and right sockets are wired with **opposite polarity**. With some aftermarket cables, one driver then pushes while the other pulls ("out of phase"). It isn't dangerous, but it sounds wrong. This is an owner report that I could not confirm with Moondrop, so test your own pair.

1. Stock cable in the MX1's **3.5 mm** output. Play a track with a strong centred voice and a bass line. This is the reference.
2. Stop playback. Change to the 4.4 mm cable and the 4.4 mm output. Play the same part at a similar loudness.
3. Compare:

| What you hear | Meaning |
|---|---|
| Voice solid in the middle, same bass as before | ✅ In phase. Done |
| Voice vague or "around the head", bass nearly gone | ❌ Out of phase |

**Fix:** stop playback, pull the 2-pin plug on **one side only**, rotate it 180° and plug it back in. Test again. If the plug is shaped so that it only goes in one way, don't force it; use the stock cable on 3.5 mm.

Pull on the plug, never on the wire. 2-pin contacts bend easily.

### Test the COZOY D1 too

The two headphones have swapped cables, so the D1 now runs on a Moondrop cable. If Moondrop wired that cable to match unusual sockets on the Old Fashioned, the D1 could be the one that ends up out of phase. This is a possibility, not a known fault.

Play the same track on the D1 through the MX1's **3.5 mm** output, starting at minimum volume. Voice solid in the middle and normal bass: fine. Voice vague and bass gone, even with a good eartip seal: use the same one-side fix.

## Step 3: MX1 settings

| Setting | Recommendation |
|---|---|
| Gain | Low first. High only if low gets too quiet, for example with the full EQ in Step 5 |
| Start volume | Minimum. Start the music, put the headphone on, then raise it slowly |
| UAPP, no EQ | `Use USB DAC` on, bit-perfect `When possible`, UAPP EQ off ([[05-UAPP-Settings-Reference]]) |
| UAPP, with EQ | Bit-perfect off, one EQ on, preamp lowered |
| Windows output | `Headphones (BGVP MX1)`, FxSound and spatial sound off |

### ⚠️ Changing back to the COZOY D1

The D1 is much more sensitive: roughly **19 dB** louder from the same output voltage. It now uses the 3.5 mm output, which has a lower maximum, but it is still the much louder one. **Always turn the MX1 down to minimum before plugging in the D1.** This matters more than any other setting here.

Plug in only one headphone at a time: unplug the 4.4 mm cable before using the 3.5 mm output.

(Estimate: 109 dB/Vrms from Moondrop, against RAA's measured 113 dB/mW for the D1, converted to about 128 dB/Vrms. Different sources and methods, so take it as a size, not an exact number.)

### Is the MX1 strong enough?

| | Voltage | Approximate loudness |
|---|---|---|
| Comfortable listening | 0.035 Vrms | 80 dB |
| MX1 3.5 mm maximum | 2 Vrms | 115 dB |
| MX1 4.4 mm maximum (320 mW into 32 Ω) | about 3.2 Vrms | 119 dB |

Both outputs can go far beyond a safe level. The WHO guide for adults is about 80 dB for up to 40 hours a week, and every 3 dB more halves the time. Open headphones tempt you to turn up over outside noise: move to a quieter place instead.

## Step 4: Fit comes before EQ

An on-ear headphone changes its sound with its position. Owners report more bass and darker treble after moving the cups or bending the headband.

1. Extend the band until the cups sit centred over the ear canals, with no gap at the bottom.
2. Move both cups a few millimetres forward, then back, while a familiar song plays. Keep the position with the fullest bass and a natural voice.
3. Move hair and glasses arms out from under the foam where possible.
4. Give it 20 to 30 minutes before you judge.

Don't bend the headband hard for more pressure: it is hard to undo and makes it less comfortable. The clamp is light by design, so the headphone shifts when you move. The bare metal band bothers some heads; a soft cloth sleeve is a cheap test.

## Step 5: Sound and EQ

| Region | What to expect |
|---|---|
| Sub-bass | Falls away steeply. Six measurement rigs put 20 Hz about 16–20 dB below 500 Hz |
| Mid-bass | Clean and polite, not punchy |
| Mids and vocals | The strong side. Forward around 2–3 kHz; some find it shouty |
| Treble | Mostly smooth. Changes a lot with cup position |
| Stage | Open and fairly wide for its size, with little depth |

Reviewers disagree on the whole: most hear a natural balance, a sizeable minority hear it as thin or bright. Your ears decide.

**First days: no EQ.** Then one of these:

### A. Small and safe (a listening experiment, not a measured correction)

| Goal | Filter | Preamp |
|---|---|---|
| More warmth | Low shelf, 105 Hz, +3 dB, Q 0.71 | -3 dB |
| Less shouty voice | Peak, 3000 Hz, -2 dB, Q 0.9 | 0 dB |
| Both | Both filters | -3 dB |

Q is the width of a filter: a higher number is narrower.

### B. Full correction by oratory1990

Target: Harman AE/OE 2018. Rig: GRAS 45CC. Date on the sheet: 2026-02-09. Values read from the original PDF.

| Band | Type | Frequency | Gain | Q |
|---|---|---|---|---|
| 1 | Low shelf | 55 Hz | +9.0 dB | 0.71 |
| 2 | Low shelf | 105 Hz | +5.5 dB | 0.71 |
| 3 | Peak | 180 Hz | -4.0 dB | 0.65 |
| 4 | Peak | 3050 Hz | -8.0 dB | 0.9 |
| 5 | Peak | 3300 Hz | -2.3 dB | 5.0 |
| 6 | High shelf | 4500 Hz | -1.0 dB | 0.71 |
| 7 | Peak | 4650 Hz | -5.0 dB | 6.0 |
| 8 | Peak | 4700 Hz | +9.5 dB | 1.2 |
| 9 | Peak | 7500 Hz | -2.0 dB | 3.0 |
| 10 | High shelf | 10000 Hz | +0.5 dB | 0.71 |
| | **Preamp** | | **-14.5 dB** | |

For Equalizer APO on Windows:

```text
Preamp: -14.5 dB
Filter 1: ON LSC Fc 55 Hz Gain 9.0 dB Q 0.71
Filter 2: ON LSC Fc 105 Hz Gain 5.5 dB Q 0.71
Filter 3: ON PK Fc 180 Hz Gain -4.0 dB Q 0.65
Filter 4: ON PK Fc 3050 Hz Gain -8.0 dB Q 0.9
Filter 5: ON PK Fc 3300 Hz Gain -2.3 dB Q 5.0
Filter 6: ON HSC Fc 4500 Hz Gain -1.0 dB Q 0.71
Filter 7: ON PK Fc 4650 Hz Gain -5.0 dB Q 6.0
Filter 8: ON PK Fc 4700 Hz Gain 9.5 dB Q 1.2
Filter 9: ON PK Fc 7500 Hz Gain -2.0 dB Q 3.0
Filter 10: ON HSC Fc 10000 Hz Gain 0.5 dB Q 0.71
```

Before using it:

- **It is a large change.** About 14 dB more deep bass makes a small open driver work hard. Keep the volume moderate, and go back if you hear buzzing or rattling.
- **Too much bass?** Lower band 2 first; the author marks it as the bass preference control. Band 5 is for shoutiness, band 9 for airiness.
- **The narrow bands around 4.7 kHz** depend on exact cup position and may not fit your ear. Try the preset with bands 7 and 8 off too.
- **The MX1's own PEQ has 8 bands,** so this 10-band preset doesn't fit. Use Equalizer APO on Windows.
- **It will sound quieter** because of the preamp. Match the loudness before comparing ([[11-Listening-and-A-B-Testing]]).
- **Turn it off for other headphones.** The filters follow the MX1, not the headphone. On the D1 this would be far too much bass.

Use only one EQ at a time: MX1 **or** Windows **or** UAPP.

## What NOT to buy

- **No new DAC or amplifier.** The MX1 is far above what is needed.
- **No expensive cable.** It can't change the bass. Replace it only if it is broken, the wrong type or uncomfortable.
- **No pads for better sound yet.** One reviewer measured Yaxi pads within about 1 dB of the stock foam. Buy pads when the foam wears out or for comfort. Koss-size pads are reported to fit.
- **A real 4.4 mm cable** only makes sense if you want one cable type on the MX1. The stock cable on 3.5 mm is free and good enough.

## Care

- The cups pop off the headband and the headband doesn't fold. Carry it in a small box, not loose in a bag.
- Foam pads are wear parts. Let them dry after use and keep them out of the sun.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| No bass, voice vague | Polarity (Step 2), then cup position (Step 4) |
| A little thin, voice solid in the middle | Normal tuning. Position first, then EQ A |
| One side silent or crackling | Reseat the 2-pin plug, then swap the cable. Some owners report a faulty stock cable |
| Too quiet | Check the MX1 volume and the EQ preamp, then high gain from minimum volume |
| MX1 seems dead | It powers on only with a headphone plugged in |
| Buzzing on bass notes | Lower the bass filters or the volume; look for a hair on the driver |

## Not checked

- The polarity of both headphones after the cable swap (Step 2).
- The Thai price and warranty: no reliable listing found on 2026-12-26. The US launch price was $24.99.
- The low-gain output voltage of the MX1.
- The EQ presets were not loaded or listened to on this PC.

## My listening notes

| Date | Cable and output | EQ | Impression |
|---|---|---|---|
| | | | |

## Related notes

- [[08-MX1-Output-Compatibility]]: which output for which headphone
- [[08-4.4mm-Balanced-Audio]]: connector versus circuit
- [[02-Listening-Test-and-EQ-Workflow]]: how to compare fairly
- [[03-Desktop-Audio-Software-Options]]: Equalizer APO and Peace
- [[04-Frequency-Response-and-EQ]]: what the filters do
- [[12-Audio-Decision-Matrix]]: before buying anything

## Sources

Opened on 2026-12-26.

- Moondrop, official specifications: https://moondroplab.com/en/products/old-fashioned
- oratory1990, EQ sheet (PDF): https://www.dropbox.com/scl/fi/5jeyezincdn0y0084suxh/Moondrop-Old-Fashioned.pdf?rlkey=l0z8lweair8g8pkq6nz66pxbm
- Audiowords, summary of 39 sources, updated 2026-10-28 (rig comparison, pads, polarity and owner reports): https://www.audiowords.net/reviews/moondrop-old-fashioned
- Headfonics review, 2026-04-24: https://headfonics.com/moondrop-old-fashioned-review/
- Pragmatic Audio review and measurements, 2026-03-03: https://www.pragmaticaudio.com/reviews/2026/03/moondrop-old-fashioned-40mm-on-ear-headphone/
- Pragmatic Audio, COZOY D1 connector: https://www.pragmaticaudio.com/reviews/2026/02/cozoy-d1/
- Ichos, BGVP MX1 power, gain and PEQ: https://ichos-reviews.com/bgvp-mx1-review/

Polarity thread on Reddit, known only through Audiowords because the page refused to open: https://www.reddit.com/r/MoondropLab/comments/1qlywqm/
