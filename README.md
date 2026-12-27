# KiCad library: PCM5102A DAC and PCM1808 ADC breakout modules

Symbols, footprints and 3D models for the common PCM5102A (I2S DAC) and PCM1808 (I2S ADC) breakout boards, drawn so the module plugs into female pin sockets on your PCB (8.5 mm socket height assumed in the 3D models).

| Part | Symbol / footprint | Pins |
|---|---|---|
| PCM5102A DAC module | `PCM_Modules:PCM5102A_Module` | Column 1-9: FLT, DEMP, XSMT, FMT, A3V3, AGND, R, AGND, L. Row 10-15: SCK, BCK, DIN, LCK, GND, VIN |
| PCM1808 ADC module | `PCM_Modules:PCM1808_Module` | 1 R_IN, 2 GND_IN, 3 L_IN, 4 FMT, 5 MD1, 6 MD0, 7 GND, 8 3V3, 9 5V, 10 BCK, 11 OUT, 12 LRC, 13 SCK, 14 GND, 15 3V3, plus 4 x 4.0 mm mounting holes |

## Use
1. Add `PCM_Modules.kicad_sym` in Preferences > Manage Symbol Libraries.
2. Add `PCM_Modules.pretty` in Preferences > Manage Footprint Libraries.
3. Put `3d/` somewhere and point the footprints' model path at it (or set a path variable).

## Read this before ordering a board
- Pad positions were taken from photos and a hand-made 3D model, not from a manufacturer drawing. **Measure your own module** and compare it with the footprint. In particular the PCM5102A pin 1 to pin 2 gap may be about 3.4 mm on real boards, while the footprint uses 2.54 mm.
- Boards differ between sellers. The PCM5102A has solder-bridge pads on the back (numbered 1-4; bridge 4 sets XSMT high). They are not modelled.
- Use continuity test to find the middle pad on the solder bridge sets  that it is connected to... Not all boards use the same number to indicate it, usualy 3 or 4,this one bridges to H and the other 3 to L... SCK HAS TO connect to power ground next to Vin or you will have smears and stutters in the sound due to incorrect clock setup.


- On the PCM1808 module the two 3V3 pins (8 and 15) are one net.
- Not yet tested in a fabricated board. Feedback and corrections are welcome via issues.

## Licence
CC-BY-SA 4.0. See LICENSE. (Add the usual KiCad library exception text if you want designs that use the parts to stay unrestricted.)
