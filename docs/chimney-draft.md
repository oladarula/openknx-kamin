# Chimney draft (differential pressure)

## Principle

Differential pressure between the flue pipe (negative pressure) and the room. Typical draft for wood stoves and fireplaces: 10–25 Pa negative pressure. Too little draft: smoke comes out. Too much: fuel burns too fast.

## Sensor

Sensirion SDP810-125Pa (I²C, address 0x25), alternatives SDP31 (±500 Pa) / SDP32 (±125 Pa).

- Port "+" to room air, port "−" via tube to the flue pipe (or the other way round and flip the sign in firmware)
- Keep the sensor out of the hot zone, tube sloping down to the flue pipe so condensate drains back
- Check range, resolution and temperature compensation in the datasheet

## Firmware plan

1. Fork OGM-SensorDevices: new class `SensorSDP8xx : public Sensor`, modelled on the existing I²C drivers (e.g. `SensorSHT3x`)
   - non-blocking (state machine like the other drivers), continuous mode, average over a few seconds
   - new sensor ID, e.g. `SENS_SDP8XX`, in `Sensor.h` and `SensorFactory.cpp`
2. New measurement "differential pressure" (Pa). Check whether `MeasureType` in `Sensor.h` needs a new entry, since "air pressure" is absolute hPa.
3. OFM-SensorModule: sensor choice + communication object "chimney draft" (DPT 9.006 Pa) in `Sensormodul.share.xml`, send on change / cyclically like the other values
4. Zero-point adjustment as an ETS parameter (offset in 0.1 Pa) or via an object "set zero" with a cold fireplace

## Open questions

- Does OpenKNX already have an SDP driver (ask in the forum)?
- Can the sensor module use two hardware sensors at once (PT100 + SDP), or does it need a second sensor slot?
