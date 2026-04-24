# APC Mini MK2 — MIDI Communications Spec

Source: Akai Professional Communications Protocol v1.0

---

## Physical Layout

```
Col:   0    1    2    3    4    5    6    7   │ Right col
     ┌────┬────┬────┬────┬────┬────┬────┬────┬────┐
Row7 │ 56 │ 57 │ 58 │ 59 │ 60 │ 61 │ 62 │ 63 │112 │ Scene Launch 1
Row6 │ 48 │ 49 │ 50 │ 51 │ 52 │ 53 │ 54 │ 55 │113 │ Scene Launch 2
Row5 │ 40 │ 41 │ 42 │ 43 │ 44 │ 45 │ 46 │ 47 │114 │ Scene Launch 3
Row4 │ 32 │ 33 │ 34 │ 35 │ 36 │ 37 │ 38 │ 39 │115 │ Scene Launch 4
Row3 │ 24 │ 25 │ 26 │ 27 │ 28 │ 29 │ 30 │ 31 │116 │ Scene Launch 5
Row2 │ 16 │ 17 │ 18 │ 19 │ 20 │ 21 │ 22 │ 23 │117 │ Scene Launch 6
Row1 │  8 │  9 │ 10 │ 11 │ 12 │ 13 │ 14 │ 15 │118 │ Scene Launch 7
Row0 │  0 │  1 │  2 │  3 │  4 │  5 │  6 │  7 │119 │ Scene Launch 8
     └────┴────┴────┴────┴────┴────┴────┴────┴────┘
       100  101  102  103  104  105  106  107       ← Track Buttons 1–8
     ════════════════════════════════════════════
      F1   F2   F3   F4   F5   F6   F7   F8   FM   ← Faders (CC)
      48   49   50   51   52   53   54   55   56
```

Note formula for grid pads: `note = row * 8 + col` (row 0 = bottom)

---

## Button Note Numbers

| Button            | Notes (hex)     | Notes (dec) | LED type     | Port |
|-------------------|-----------------|-------------|--------------|------|
| Grid pads 8×8     | 0x00–0x3F       | 0–63        | RGB          | 0    |
| Track Buttons 1–8 | 0x64–0x6B       | 100–107     | Red (single) | 0    |
| Scene Launch 1–8  | 0x70–0x77       | 112–119     | Green (single)| 0   |
| Shift             | 0x7A            | 122         | None         | 0    |

---

## Fader CC Numbers (Port 0, Channel 0)

| Fader    | CC (hex) | CC (dec) |
|----------|----------|----------|
| Ch 1     | 0x30     | 48       |
| Ch 2     | 0x31     | 49       |
| Ch 3     | 0x32     | 50       |
| Ch 4     | 0x33     | 51       |
| Ch 5     | 0x34     | 52       |
| Ch 6     | 0x35     | 53       |
| Ch 7     | 0x36     | 54       |
| Ch 8     | 0x37     | 55       |
| Master   | 0x38     | 56       |

---

## LED Control — RGB Grid Pads (Note On)

Send a 3-byte Note On. The MIDI channel controls brightness/behaviour; the velocity selects colour from the 128-entry palette.

```
[status] [note] [velocity]
```

| MIDI Channel | Status byte | Behaviour          |
|-------------|-------------|---------------------|
| 0           | 0x90        | Solid 10% brightness |
| 1           | 0x91        | Solid 25%           |
| 2           | 0x92        | Solid 50%           |
| 3           | 0x93        | Solid 65%           |
| 4           | 0x94        | Solid 75%           |
| 5           | 0x95        | Solid 90%           |
| **6**       | **0x96**    | **Solid 100%** ← use this |
| 7           | 0x97        | Pulse 1/16          |
| 8           | 0x98        | Pulse 1/8           |
| 9           | 0x99        | Pulse 1/4           |
| 10          | 0x9A        | Pulse 1/2           |
| 11          | 0x9B        | Blink 1/24          |
| 12          | 0x9C        | Blink 1/16          |
| 13          | 0x9D        | Blink 1/8           |
| 14          | 0x9E        | Blink 1/4           |
| 15          | 0x9F        | Blink 1/2           |

**Turn off:** send velocity `0x00` on any channel (e.g. `0x90 <note> 0x00`).

### Example — pad 0, solid red at full brightness
```
0x96 0x00 0x05
```

---

## LED Control — Single-colour Buttons (Track / Scene)

Always use channel 0 (`0x90`). Blink/pulse channels do NOT apply.

```
0x90  <button_note>  <velocity>
```

| Velocity | Behaviour |
|----------|-----------|
| 0x00     | LED off   |
| 0x01     | LED on    |
| 0x02     | LED blink |
| 0x03–0x7F| LED on    |

---

## Velocity → Colour Palette (128 entries)

Use the closest-match colour for the Note On velocity method.

| Vel | Hex       | Vel | Hex       | Vel | Hex       | Vel | Hex       |
|-----|-----------|-----|-----------|-----|-----------|-----|-----------|
| 0   | #000000   | 32  | #4CFFB7   | 64  | #033900   | 96  | #FF7F00   |
| 1   | #1E1E1E   | 33  | #00FF99   | 65  | #005735   | 97  | #B9B000   |
| 2   | #7F7F7F   | 34  | #005935   | 66  | #00547F   | 98  | #90FF00   |
| 3   | #FFFFFF   | 35  | #001912   | 67  | #0000FF   | 99  | #835D07   |
| 4   | #FF4C4C   | 36  | #4CC3FF   | 68  | #00454F   | 100 | #392B00   |
| 5   | #FF0000   | 37  | #00A9FF   | 69  | #2500CC   | 101 | #144C10   |
| 6   | #590000   | 38  | #004152   | 70  | #7F7F7F   | 102 | #0D5038   |
| 7   | #190000   | 39  | #001019   | 71  | #202020   | 103 | #15152A   |
| 8   | #FFBD6C   | 40  | #4C88FF   | 72  | #FF0000   | 104 | #16205A   |
| 9   | #FF5400   | 41  | #0055FF   | 73  | #BDFF2D   | 105 | #693C1C   |
| 10  | #591D00   | 42  | #001D59   | 74  | #AFED06   | 106 | #A8000A   |
| 11  | #271B00   | 43  | #000819   | 75  | #64FF09   | 107 | #DE513D   |
| 12  | #FFFF4C   | 44  | #4C4CFF   | 76  | #108B00   | 108 | #D86A1C   |
| 13  | #FFFF00   | 45  | #0000FF   | 77  | #00FF87   | 109 | #FFE126   |
| 14  | #595900   | 46  | #000059   | 78  | #00A9FF   | 110 | #9EE12F   |
| 15  | #191900   | 47  | #000019   | 79  | #002AFF   | 111 | #67B50F   |
| 16  | #88FF4C   | 48  | #874CFF   | 80  | #3F00FF   | 112 | #1E1E30   |
| 17  | #54FF00   | 49  | #5400FF   | 81  | #7A00FF   | 113 | #DCFF6B   |
| 18  | #1D5900   | 50  | #190064   | 82  | #B21A7D   | 114 | #80FFBD   |
| 19  | #142B00   | 51  | #0F0030   | 83  | #402100   | 115 | #9A99FF   |
| 20  | #4CFF4C   | 52  | #FF4CFF   | 84  | #FF4A00   | 116 | #8E66FF   |
| 21  | #00FF00   | 53  | #FF00FF   | 85  | #88E106   | 117 | #404040   |
| 22  | #005900   | 54  | #590059   | 86  | #72FF15   | 118 | #757575   |
| 23  | #001900   | 55  | #190019   | 87  | #00FF00   | 119 | #E0FFFF   |
| 24  | #4CFF5E   | 56  | #FF4C87   | 88  | #3BFF26   | 120 | #A00000   |
| 25  | #00FF19   | 57  | #FF0054   | 89  | #59FF71   | 121 | #350000   |
| 26  | #00590D   | 58  | #59001D   | 90  | #38FFCC   | 122 | #1AD000   |
| 27  | #001902   | 59  | #220013   | 91  | #5B8AFF   | 123 | #074200   |
| 28  | #4CFF88   | 60  | #FF1500   | 92  | #3151C6   | 124 | #B9B000   |
| 29  | #00FF55   | 61  | #993500   | 93  | #877FE9   | 125 | #3F3100   |
| 30  | #00591D   | 62  | #795100   | 94  | #D31DFF   | 126 | #B35F00   |
| 31  | #001F12   | 63  | #436400   | 95  | #FF005D   | 127 | #4B1502   |

---

## LED Control — RGB SysEx (grid pads only, 0–63)

Full 24-bit colour control. Each R/G/B value (0–255) is split into two 7-bit MIDI bytes.

```
F0 47 7F 4F 24 <lenH> <lenL> <startPad> <endPad> <rH> <rL> <gH> <gL> <bH> <bL> ... F7
```

| Byte | Value    | Description                        |
|------|----------|------------------------------------|
| 1    | 0xF0     | SysEx start                        |
| 2    | 0x47     | Akai manufacturer ID               |
| 3    | 0x7F     | Device ID (broadcast)              |
| 4    | 0x4F     | APC Mini MK2 product ID            |
| 5    | 0x24     | LED colour command                 |
| 6    | lenH     | Data byte count MSB                |
| 7    | lenL     | Data byte count LSB                |
| 8    | startPad | First pad index (0x00–0x3F)        |
| 9    | endPad   | Last pad index (0x00–0x3F)         |
| 10   | rH       | Red MSB (bit 7 of R, 0 or 1)       |
| 11   | rL       | Red LSB (bits 0–6 of R, 0–127)     |
| 12   | gH       | Green MSB                          |
| 13   | gL       | Green LSB                          |
| 14   | bH       | Blue MSB                           |
| 15   | bL       | Blue LSB                           |
| …    | …        | Repeat bytes 8–15 for more pads    |
| last | 0xF7     | SysEx end                          |

**Length field** = number of data bytes (bytes 8 onward, excluding F7).  
Single pad: `lenH=0x00, lenL=0x08`. Each additional pad adds 8 bytes.

**Colour encoding:**
```
rH = r >> 7        // 0 or 1
rL = r & 0x7F      // 0–127
```

### Example — single pad (note 0) set to pure red (255, 0, 0)
```
F0 47 7F 4F 24 00 08 00 00 01 7F 00 00 00 00 F7
```

### Example — set pads 0–7 all to blue (0, 0, 255) in one message
```
F0 47 7F 4F 24 00 40
  00 00 00 00 00 00 01 7F   ← pad 0
  01 01 00 00 00 00 01 7F   ← pad 1
  ...                       ← pads 2–6
  07 07 00 00 00 00 01 7F   ← pad 7
F7
```
(lenH=0x00, lenL=0x40 = 64 bytes for 8 pads)

---

## SysEx — Introduction Message

**Must be sent before any LED commands.** Initialises the device and signals app version.

```
F0 47 7F 4F 60 00 04 00 <versionHigh> <versionLow> <bugfix> F7
```

Example (app version 0.1.0):
```
F0 47 7F 4F 60 00 04 00 00 01 00 F7
```

The device responds with the current fader positions:
```
F0 47 7F 4F 61 00 04 <F1> <F2> <F3> <F4> <F5> <F6> <F7> <F8> <F9> F7
```

---

## SysEx — Device Enquiry (standard MMC)

```
F0 7E 00 06 01 F7
```

Response includes firmware version, serial number, and device ID.

---

## Quick Reference — Common Operations

```javascript
// Initialise device (do this first, on connect)
output.send([0xF0, 0x47, 0x7F, 0x4F, 0x60, 0x00, 0x04, 0x00, 0x00, 0x01, 0x00, 0xF7]);

// Set pad N to RGB colour via SysEx (grid pads 0–63 only)
const r = 255, g = 128, b = 0;
output.send([0xF0, 0x47, 0x7F, 0x4F, 0x24, 0x00, 0x08,
             note, note,
             r >> 7, r & 0x7F,
             g >> 7, g & 0x7F,
             b >> 7, b & 0x7F,
             0xF7]);

// Set pad N to palette colour via Note On at 100% brightness
output.send([0x96, note, velocityIndex]);  // channel 6 = 100% solid

// Turn off pad N
output.send([0x90, note, 0]);

// Turn on a single-colour button (track/scene)
output.send([0x90, note, 0x01]);  // on
output.send([0x90, note, 0x02]);  // blink
output.send([0x90, note, 0x00]);  // off
```
