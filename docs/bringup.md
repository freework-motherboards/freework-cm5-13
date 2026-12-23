# Bring-up notes, first batch

Mainboard Y45 with CM5 bridge Y47, as of 22 December 2026. These results come from individual boards on the bench. They don't tell you the yield.

## Reworks

Directions assume the top side is facing you with the display connector (J9000) at the top left.

| Part | Problem | Fix |
|---|---|---|
| U16005, U9124 | Both found rotated 180° on one board. U16005 got very hot when the SSD rail came on. | Pin 1 goes bottom left. Replace the parts, SN74LVC3G07DCUR. Check every board; we don't know that the whole batch is wrong. |
| U17300 (service EC) | Needed correcting on one board | Pin 1 goes top left, toward U17301. The printed dot can be clipped. |
| D11000 | Pulls the host button line toward ground | Remove |
| C16005 | Needed correcting on one board. The exact fault wasn't written down. | Check the joints. It has no polarity. |
| R17002 (back side) | Ties two strap pins of the service USB hub together | Remove if the hub doesn't show up over USB |

## Before applying power

1. Check the bridge orientation. It also fits turned 180°, which shorts the 5 V rail to ground.
2. Measure 5 V (TP4001) to ground. One board read about 180 Ω with the bridge fitted correctly, and about 1 Ω with it reversed.
3. Measure 3.3 V (TP4002) to ground. The same board read about 200 Ω.
4. Leave the battery unplugged.

## Measured

Adapter power, no battery.

| | |
|---|---|
| Main rails good after request | 24 ms |
| 5 V at the bridge | 5.08 to 5.11 V |
| 3.3 V main | 3.31 to 3.33 V |
| SSD 3.3 V | 3.30 to 3.33 V |
| VSYS | 16.7 to 16.8 V |
| NVMe link | 5.0 GT/s x1 |

## Display validation awaits a replacement 2.2K module

The CM5 sent 2256 × 1504 at 60 Hz, and the NCS8803 bridge received that timing. Linux used an EDID override because the bridge still advertised 1080p. On the installed panel, hot-plug stayed low, the eDP link never trained, and the screen stayed dark.

The backlight supply should reach about 9 V. During startup it stayed below 0.2 V while delivering 1.06–1.19 A, before backlight enable or brightness PWM was asserted. With power disconnected, the meter showed continuity across C9163 while the display harness was plugged into J9000. The continuity beep stopped when the harness was unplugged. That check narrowed the fault to the connected display path. The builder reports that testing identified a shorted backlight in the display module itself.

End-to-end validation is on hold until a known-good Framework Laptop 13 **2.2K display module (2256 × 1504, 60 Hz)** is available. With the replacement fitted, the remaining checks are panel hot-plug, successful eDP link training, a stable backlight supply under load, and a visible test pattern.
