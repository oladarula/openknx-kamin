# Phase 1 parts list (PT100 only)

| Qty | Part | Note | Source |
|---|---|---|---|
| 1 | Raspberry Pi Pico (RP2040, plain, not W, not Pico 2) | the build target is RP2040 | any electronics shop |
| 1 | PiPico-BCU-Connector PCB (V00.04 or later) | V00.03 has a bug in reset/prog buttons | Ing-Dom shop (muster.ing-dom.de) or own order from the KiCad/Gerber files in OpenKNX/OpenKNX `Hardware/OpenKNX/PiPico_BCU_Connector` |
| 1 | NanoBCU V2, NCN5130 preferred, **3.3 V variant** | the connector feeds the Pico only from the BCU 3.3 V rail (VCC2 is not connected on the board); 3.3 V variant is the safe choice. Kit or fully assembled | Ing-Dom / sirsydom shop, see OpenKNX forum "Sammelbestellung NanoBCU" |
| 1 | WAGO 243-131 KNX terminal (J1) | | Reichelt |
| 4 | tact switches (SW1–SW4), e.g. XUNPU TS-1089S-02526 | | |
| 2 | 330 pF capacitors (C1, C2), resistors R1–R6, LEDs D1–D3 | values per connector BOM/schematic | |
| 0–1 | SMAJ40CA TVS diode (D2) | only if the BCU has none (the NanoBCU has one) | |
| 1 | MAX31865 breakout **for PT100** (430 Ω reference resistor) | e.g. Adafruit PT100 version; check the reference resistor marked "431" = 430 Ω | |
| 2–4 | pin headers / wires, small terminal block for the PT100 | | |
| 1 | enclosure | STL "Case 001" in the repo fits PCB V00.03/V00.04 (without MAX31865) - plan a bigger box | 3D print |
| opt. | USB isolator (ADuM3160 board) | for USB debugging while on the bus | |
| opt. | 100 Ω and 138.5 Ω resistors | test values: PT100 at 0 °C and 100 °C | |

Tools: soldering iron, multimeter, USB cable.

Existing: PT100 probe in the firebox. Count its wires (2/3/4) and measure it cold (~108 Ω at 20 °C).
