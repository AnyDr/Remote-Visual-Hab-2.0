# 04 — Motion & Orientation System

[RU](../ru/04_Motion_and_Orientation_System.md) · [EN](../en/04_Motion_and_Orientation_System.md) · [FC-13](../../FUNCTIONAL_CONCEPT.md) · [Hardware audit](../registers/Legacy_Hardware_Audit.md)

## 04.1 — Hardware

Schematic candidate QMI8658C. Verify revision and address (legacy 0x6B). I²C GPIO10/11, INT1 → EXIO5 and INT2 → EXIO4. Prefer accelerometer Wake on Motion through TCA9554 with brief MCU motion validation. Check INT routing to MCU, input configuration HW-F01/02 and BOOT interaction. If unavailable, evaluate periodic polling or ULP by measurement. Gyroscope off by default.

## 04.2 — Agreed behaviour

- Detect rest and pickup. Before DEEP SLEEP recognise intentional movement and filter vibration and transport shaking. Preserve touch wake on IMU failure. Motion cannot wake DEEP SLEEP.
- Auto-rotation can be disabled. Eliminate rotation-specific polling, orientation computation, timers and redraws when disabled. Other IMU users remain independent.
- Blank the display before timeout on sustained face-down placement. Check that the same placement does not immediately wake it.
- During ACTIVE movement, apply parallax to decorative layers. Controls and hitboxes stay fixed. Stop the effect at rest. Tilt or shake commands to external devices remain unapproved.

Angles, thresholds, dock behaviour, wake routing, latency, energy and rendering cost remain open. After hardware planning check PM-T03/04/08 and compare load with effects disabled. No hardware results yet.

[Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.46) · [QMI8658C](https://files.waveshare.com/wiki/ESP32-S3-Touch-LCD-1.28/QMI8658C.pdf) · [TCA9554](https://www.ti.com/lit/ds/symlink/tca9554.pdf)
