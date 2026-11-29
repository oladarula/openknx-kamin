# Notes for Claude

OpenKNX fireplace sensor for the user's house: PT100 in the flue (exhaust) and chimney draft, bus-powered, KNX only at the fireplace.

- Plan, phases, open points: `README.md`. Parts and order status: `docs/phase1-bom.md`. Draft sensor plan: `docs/chimney-draft.md`.
- Remote: `git@github.com:oladarula/openknx-kamin.git` (private). Claude pushes with its TPM key; agent and key must be loaded in the same command as `git push` (`eval "$(ssh-agent -s)"; ~/.local/bin/tpm-ssh-add`).
- Base firmware: OpenKNX OAM-RaumController (checked at `8c92fbf`), extra env in `platformio.kamin.ini`. PT100 via MAX31865 is already supported by OFM-SensorModule (`OPENKNX_SENSOR_SPI_*` defines); the SDP8xx draft sensor needs its own driver.
- Hardware: Raspberry Pi Pico (RP2040), PiPico-BCU-Connector V00.04, NanoBCU V2 3.3 V, Adafruit 3328 (MAX31865 PT100). Never USB and KNX at the same time without the USB isolator.
- House context: the fireplace probe is a PT100 (184 Ω hot, about 215 °C). The existing MDT SCN-RT2UP (1.1.51, GA 4/1/87 "Kamin Temperatur") only takes PT1000, -20…+100 °C; series-resistor fallback is described in the README. Home Assistant/KNX work for the house is a separate project (`~/src/homeassistant`).
- Status 2026-11-29: all phase 1 parts ordered; next is assembly, build, flash, ETS.
