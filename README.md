# OpenKNX fireplace sensor (Kaminsensor)

A KNX device at the fireplace (living room, ground floor). Only the KNX bus cable is available there: no 230 V, no LAN.

It measures:

1. **Firebox temperature** with the existing PT100 probe (measured 184 Ω hot, about 215 °C)
2. **Chimney draft** as differential pressure, flue pipe against room, typically 10–25 Pa

It sends both to the bus and runs entirely on bus power.

## Approach

Build on the OpenKNX application **OAM-RaumController**, which bundles the sensor module (OFM-SensorModule) and the logic module. No custom KNX stack, no custom ETS database.

| Part | State in OpenKNX | Effort |
|---|---|---|
| PT100 via MAX31865 (SPI) | **exists**: `SensorMAX31865` in OGM-SensorDevices, ETS choice "Analog (PT100/1000)", 2/3/4-wire | set pins via build flags |
| Differential pressure (Sensirion SDP8xx/SDP3x, I²C) | **missing** | own sensor driver + ETS extension |
| KNX stack, ETS application, logic | exists | none |

Versions checked (2026-11-29): OAM-RaumController `8c92fbf`, OFM-SensorModule `c5b3f06`, OGM-SensorDevices `369412c`, OGM-HardwareConfig `4f765dd`.

## Hardware (proposal)

| Part | Purpose | Note |
|---|---|---|
| Raspberry Pi Pico (RP2040) | controller | |
| OpenKNX **PiPico-BCU-Connector** | carrier Pico ↔ BCU | hardware target `DEVICE_PIPICO_BCU_CONNECTOR` exists |
| OpenKNX **NanoBCU** (NCN5120) | bus connection + 3.3 V supply | up to 20 mA bus current, about 80–100 mA at 3.3 V; kit or assembled from the Ing-Dom shop |
| MAX31865 breakout for PT100 (430 Ω reference resistor!) | PT100 readout | Adafruit board ships with 430 Ω (PT100) or 4.3 kΩ (PT1000) depending on version |
| Sensirion SDP810-125Pa (or SDP31/SDP32) | chimney draft | SDP810 ±125 Pa, hose ports |
| silicone/metal tube, T-piece | pressure tap at the flue pipe | sensor outside the hot zone, mind condensate |
| enclosure | mounted near the fireplace but cool | Pico/BCU < ~50 °C |

## Pin plan (draft, Pico)

| Function | GPIO | Source |
|---|---|---|
| KNX UART TX / RX | GP0 / GP1 | HardwareConfig PiPico-BCU-Connector |
| Prog LED / prog button / save IRQ | GP21 / GP22 / GP20 | same |
| SPI0 MISO / CS / SCK / MOSI (MAX31865) | GP16 / GP17 / GP18 / GP19 | valid SPI0 pins, not used by the connector's hardware config |
| I²C SDA / SCL (SDP8xx) | open | check which Wire bus the sensor module uses for this target |

## Build

See [`platformio.kamin.ini`](platformio.kamin.ini): an extra environment for OAM-RaumController with the MAX31865 SPI pins.

1. `git clone --recursive https://github.com/OpenKNX/OAM-RaumController.git`
2. Append the environment from `platformio.kamin.ini` to `platformio.custom.ini`
3. `pio run -e release_KAMIN_PIPICO_BCU`, flash via USB (UF2)
4. Generate and import the ETS product database the usual OpenKNX way (OpenKNXproducer / release script)

## Phases

1. **PT100 only**: Pico + NanoBCU + MAX31865 with the existing probe, values in ETS/HA. No custom code. Parts: [`docs/phase1-bom.md`](docs/phase1-bom.md).
2. **Chimney draft**: driver `SensorSDP8xx` modelled on `SensorMAX31865`/`SensorSHT3x` in a fork of OGM-SensorDevices, plus a differential-pressure measurement (Pa, DPT 9.006) in OFM-SensorModule. See [`docs/chimney-draft.md`](docs/chimney-draft.md).
3. Installation, calibration (zero point with a cold fireplace), HA integration, maybe an upstream PR to OpenKNX.

## Fallback for the temperature: PT100 on the existing MDT SCN-RT2UP

The MDT device (1.1.51, 4/1/87) only accepts PT1000 and measures -20 to +100 °C. Put a 0.1 % TK25 resistor (1 kΩ, or 909 Ω) in series with the PT100: the MDT then sees a PT1000 scaled down by 10, roughly `shown ≈ 25.6 °C + actual/10` with 1 kΩ. Its 100 °C limit then corresponds to about 700 °C in the flue (typical wood-stove flue gas: about 150–400 °C).

- Resolution and accuracy get 10× worse (0.2 K send step → 2 °C, ±0.5 K → about ±5 °C).
- Convert back in HA: reading → PT1000 resistance → minus the series resistor → PT100 temperature (Callendar-Van-Dusen); calibrate once with a cold fireplace against room temperature.
- Would make phase 1 unnecessary; OpenKNX then only for the chimney draft.

## Open points

- Current budget: Pico about 25 mA, MAX31865 about 2–3 mA, SDP810 about 4 mA, well within the NanoBCU's 80–100 mA at 3.3 V (J3 closed = 20 mA bus current, the default).
- Never connect USB and KNX at the same time without a USB isolator (PiPico-BCU-Connector wiki).
- PT100 2-, 3- or 4-wire? Count the probe's wires.
- Measure the probe cold (PT100: about 108 Ω at 20 °C).
- Driver accuracy above 200 °C (Callendar-Van-Dusen with A/B only is fine above 0 °C).
- Before phase 2, ask in the OpenKNX forum whether an SDP driver already exists.

## Sources

- OpenKNX GitHub: https://github.com/OpenKNX
- Sensor module docs (PT100/PT1000 "with extra hardware"): OFM-SensorModule `doc/Applikationsbeschreibung-Sensor.md`
- PiPico-BCU-Connector: https://github.com/OpenKNX/OpenKNX/wiki/PiPico-BCU-Connector
- MAX31865: https://www.analog.com/en/products/max31865
- OpenKNX forum, getting started: https://knx-user-forum.de/forum/projektforen/openknx/2114549-openknx-platform-support-und-einstieg
