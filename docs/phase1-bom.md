# Phase 1 parts list (PT100 only)

Status 2026-11-29: NanoBCU, PiPico-BCU-Connector, Pico and WAGO parts ordered.

R = Reichelt. Links checked 2026-11-29; prices and stock not checked.

## Core parts

| Qty | Part | Note | Source | Status |
|---|---|---|---|---|
| 1 | Raspberry Pi Pico (RP2040, plain, not W, not Pico 2) | the build target is RP2040 | R | ordered |
| 1 | PiPico-BCU-Connector PCB (V00.04 or later) | V00.03 has a bug in reset/prog buttons | Ing-Dom shop (https://muster.ing-dom.de) or own order from the Gerber files in OpenKNX/OpenKNX `Hardware/OpenKNX/PiPico_BCU_Connector` | ordered |
| 1 | NanoBCU V2, NCN5130 preferred, **3.3 V variant** | the connector feeds the Pico only from the BCU 3.3 V rail (VCC2 is not connected on the board); kit or fully assembled | Ing-Dom shop | ordered |
| 1 | MAX31865 breakout **for PT100** (430 Ω reference resistor) | Adafruit 3328. **Not** 3648, that one is PT1000. Not at Reichelt | [Adafruit 3328](https://www.adafruit.com/product/3328) (or a reseller) | |

## KNX connection (J1)

| Qty | Part | Note | Source | Status |
|---|---|---|---|---|
| 1 | KNX connector, WAGO 243-211 type (red/grey, 2-pole) | the normal bus connector | [R 404174](https://www.reichelt.de/de/de/shop/produkt/knx-buchsenklemme_0_8_mm_rm_5_75_mm_2-polig_grau_rot-404174) | ordered |
| 1 set | WAGO 243-131 solder pins | pushed into the connector, then soldered into J1 | [R 67263](https://www.reichelt.de/de/de/shop/produkt/wago_loetstifte_fuer_buchsenklemmen-67263) | ordered |

Alternative: solder two short wires to J1 and connect them with a normal 243-211.

## Connector board small parts (all SMD 0805, hand-solder pads)

Skip this section if the PCB came as a kit that includes them.

| Qty | Ref | Part | Source |
|---|---|---|---|
| 2 | R1, R4 | 2.2 kΩ 0805 | [R 443996](https://www.reichelt.de/de/de/shop/produkt/smd-widerstand_0805_2_2_kohm_125mw_1_-443996) |
| 2 | R2, R5 | 220 Ω 0805 | [R 444001](https://www.reichelt.de/de/de/shop/produkt/smd-widerstand_0805_220_ohm_125mw_1_-444001) |
| 2 | R3, R6 | 1 kΩ 0805 | [R 32886](https://www.reichelt.de/de/de/shop/produkt/smd-widerstand_0805_1_0_kohm_125_mw_1_-32886) |
| 2 | C1, C2 | 330 pF 0805 | [R 346778](https://www.reichelt.de/de/de/shop/produkt/smd-kerko_0805_330_pf_50v_10_x7r_mlcc-346778) |
| 2 | D1, D3 | LED 0805, red | [R 231639](https://www.reichelt.de/de/de/shop/produkt/led_smd_0805_rot_112_mcd_140_-231639) |
| 2 | SW1–SW4 | SMD tact switch (2 of the 4 pads: top or bottom) | board is laid out for XUNPU TS-1089S; Reichelt candidate [R 44510](https://www.reichelt.de/de/de/shop/produkt/smd-kurzhubtaster_vert_montage_hoehe_4_3mm-44510), **check size/pad layout first** |
| 0 | D2 | SMAJ40CA TVS | not needed, the NanoBCU has one |
| 1 | GN1 | female header 1×7, 2.54 mm (socket for the NanoBCU) | [R 407110](https://www.reichelt.de/de/de/shop/produkt/buchsenleiste_1-reihig_1_x_7_-_2_54_mm-407110), the footprint is "low profile": check height |

## PT100 wiring and enclosure

| Qty | Part | Note | Source |
|---|---|---|---|
| 1 | terminal block 3-pole, 3.5 mm pitch | PT100 connection if the MAX31865 board's own terminal is not enough | [R 36599](https://www.reichelt.de/de/de/shop/produkt/anschlussklemme_3-pol_1_5_mm_rm_3_5-36599) |
| 1 | small plastic enclosure, about 100 × 60 × 30 mm | STL "Case 001" in the OpenKNX repo fits the board, but not with the MAX31865 | Reichelt "Kunststoffgehäuse" or 3D print |
| some | wire, pin headers 2.54 mm | | |

## Optional

| Qty | Part | Note | Source |
|---|---|---|---|
| 1 | USB isolator | USB debugging while connected to KNX (never USB + KNX without one) | [R 321538](https://www.reichelt.de/de/de/shop/produkt/usb_isolator_galvanische_trennung-321538) |
| 1 each | 100 Ω and 137 Ω or 140 Ω resistors, 0.1 % | PT100 simulation at 0 °C and about 100 °C | Reichelt |

Tools: soldering iron (fine tip for 0805), multimeter, USB cable.

Existing: PT100 probe in the firebox. Count its wires (2/3/4) and measure it cold (about 108 Ω at 20 °C).
