# Belkin n52te Custom ZMK Config (nice!nano v2)

## Clustered Pinout Summary (Matches Final Schematic)

### PCB 1: 14-Key Matrix (Left Side Header)
- ROW1 -> P0.31
- ROW2 -> P0.29
- ROW3 -> P0.02
- COL1 -> P1.15
- COL2 -> P1.13
- COL3 -> P1.11
- COL4 -> P0.10
- COL5 -> P0.09
- Pins 9 & 10 (LED +5V / GND) -> Disconnected (NC)

### PCB 2: 5-Button Thumb Cluster (Right Side Header)
- BTN1 (D-Pad UP)    -> P0.06
- BTN2 (D-Pad LEFT)  -> P0.08
- BTN3 (D-Pad DOWN)  -> P0.17
- BTN4 (D-Pad RIGHT) -> P0.20
- BTN5 (Extra Thumb) -> P0.22 (Hold = Momentary Layer 1)
- Common GND         -> Unpopulated GND on nice!nano v2

### PCB 3: Scroll Wheel & Separate Button (Right Side Header)
- ENC_A        -> P0.24
- ENC_B        -> P1.00
- CLICK_BTN    -> P0.11 (Layer 0 = Spacebar | Layer 1 = ZMK Studio Unlock)
- Common GND   -> Unpopulated GND on nice!nano v2

### Power & LiPo Battery
- LiPo (+) -> SPDT Slide Switch COM; Switch ON -> B+ on nice!nano v2 (Switch OFF left NC)
- LiPo (-) -> Direct to B- on nice!nano v2

## ZMK Studio Live Remapping
1. Flash the compiled `n52te_custom-nice_nano_v2-zmk.uf2` firmware onto your nice!nano v2.
2. Keep the keypad plugged in via USB-C and open https://zmk.studio in Chrome or Edge.
3. Hold **BTN5** (Extra Thumb on PCB 2) and press the **Separate Button on PCB 3** (`&studio_unlock`) to unlock live remapping.
