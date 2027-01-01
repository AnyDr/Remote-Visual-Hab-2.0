# 02 — Power Supply & Battery Management

**Status:** 02.1 approved on 2027-01-01. Schematic review only; physical qualification pending. 02.2 Battery & Charging design direction agreed; autonomy target and component qualification open. No hardware modifications or firmware implementation approved.

[Functional Concept — FC-13](../../FUNCTIONAL_CONCEPT.md) · [Main Controller](01_Main_Controller.md) · [Legacy Hardware Audit](../registers/Legacy_Hardware_Audit.md) · [Русский](../ru/02_Power_Supply_and_Battery_Management.md)

## 02.1 — Power Architecture

### Approved decisions

| ID | Decision |
|---|---|
| PWR-01 | Retain the existing Waveshare power architecture as the baseline. Do not redesign the power board without evidence and a separate decision. |
| PWR-02 | Use the onboard power button and MCU-controlled battery power latch. Qualify cold start, retention, reset, USB transitions and shutdown. |
| PWR-03 | Retain the FC-13 states; distinguish MCU Deep Sleep from hardware OFF. Individually powered peripherals may only be put into their supported low-power modes on the existing board. |
| PWR-04 | Measure whole-board current and actual charging behaviour before considering hardware modifications. |
| PWR-05 | Select the battery only after checking compatibility with the ETA6098 charge profile, electrical protection and enclosure. |

### Schematic topology and interfaces

Source: the pinned Waveshare schematic below; confirm physical board revision and populated parts. USB-C VBUS (USB_5V, nominal 5 V) feeds the ETA6098 charger and VCC via D3 (MBR230LSFT1G), independently of the battery latch. CC pins have 5.1 kΩ pull-downs, not a PD negotiation controller. Do not apply a higher USB voltage; charger OVP does not protect the direct VCC path. J1 is a single-cell battery connector (pin 1 BAT, pin 2 GND according to schematic); verify connector family, polarity and ratings before connection.

| Signal / component | Purpose and constraint |
|---|---|
| Q1/Q2 AO3401, T1 S8050 | Battery-to-VCC switch. Pressing Key1 enables Q1; GPIO7 HIGH (BAT_Control) drives T1 to latch it. GPIO7 LOW releases the latch after the key is released. Q2 is controlled by USB_5V and nominally isolates the battery supply path during USB operation. Qualify switchover and fallback when USB is removed. |
| GPIO6 / Key_BAT | Active-low power-key input. Candidate RTC wake source from Deep Sleep; qualify together with GPIO7 retention and boot handover. |
| U4 MP1605GTF-Z | Buck converter from VCC; EN tied to VCC, common 3.3 V rail. 0.6 V feedback with 200 kΩ / 44.2 kΩ gives approximately 3.315 V. Manufacturer rating up to 2 A, VIN 2.3–5.5 V; this does not establish board current capability or usable battery voltage down to 2.3 V. No boost when battery voltage falls. |
| GPIO8 / BAT_ADC | R5 200 kΩ / R11 100 kΩ, C9 100 nF. Nominal divider 3:1; at 4.2 V input, 1.4 V ADC. Divider draws 14 µA at 4.2 V even when main rail is off. Calibrate ADC; check leakage/backfeed into the unpowered MCU. |
| GPIO5 | PWM LCD backlight switch; separate LCD sleep command requires driver qualification. |
| ETA6098 / R8 82 kΩ | Typical 2 A CC charge current, 4.2 V CV (4.16–4.24 V), 200 mA preconditioning, 130 mA termination per datasheet. No MCU charge enable/current control, cell NTC input or direct STAT feedback on schematic. STAT drives a charge LED; no verified fuel gauge/current sensor. No independent cell-protection circuit identified on board. |
| PCF85063ATL / J2 | RTC supply via D2 from 3V3 and separate backup connector. Verify backup cell type, voltage, charge path and leakage before fitting any cell. |

The LCD, touch, IMU, SD, microphone, DAC and I/O expander share the 3.3 V rail; audio amplifier NS8002 has VCC through R37. DAC XSMT is tied high and amplifier SD is tied low (active amplifier). DAC may enter automatic power save when audio clocks stop. No separately switched supply rails are identified for these devices. Touch INT is GPIO4; IMU interrupts pass through TCA9554PWR. The expander INT is shown on GPIO0, a boot-strapping pin: confirm assembly, interrupt behaviour and boot/wake interactions before relying on it. Do not assert hardware support until tested.

### Power implications and open checks

- Estimated continuous loads with the latch held: T1 base drive ~2.6 mA (3.3 V, assumed VBE 0.7 V, R7 1 kΩ), VCC power LED ~1 mA (depends on LED Vf and VCC), NS8002 quiescent current typical 6 mA from datasheet. Order of 9–10 mA combined is an illustrative estimate, not a measured board current or a guaranteed minimum. Other loads and operating conditions remain unknown. Deep Sleep is not a battery disconnect.
- OFF releases the main battery-powered rail when USB is absent; the charger and BAT divider remain connected. USB powers VCC even if the latch is released. Check residual current, transitions and unintended backfeed; do not use OFF as a substitute for cell protection.
- Low/critical/minimum-safe battery thresholds must be derived from battery specifications, regulation and sag under actual loads. Verify charging voltage/current/temperature; include source and connector current budgets and simultaneous load. The charger’s internal thermal control does not measure cell temperature.
- Preserve the FC-13 wake policy (touch/motion before Deep Sleep; power key only from Deep Sleep if feasible without modification). Keep GPIO7 held as required for Deep Sleep. Ensure key release and latch retention through sleep and startup; verify boot from battery and USB separately. No numeric inactivity or battery thresholds approved yet.
- Hardware checks are pending: HW-T11–HW-T18 / PM-T01–PM-T12 and MCU-T08/T09 as applicable. Include real ACTIVE/IDLE/SCREEN OFF/STANDBY/DEEP SLEEP/OFF current, ADC calibration, power-key/USB transitions, charger current and thermal behaviour. Include closed encoder contact leakage in future Plan A tests. No PASS claimed.

### Primary sources

- [Waveshare official schematic, pinned revision](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.46/blob/119d787ed8361a0d4764fce58e34b74e658adc66/hardware/schematic/ESP32-S3-Touch-LCD-1.46-Schematic.pdf)
- [Waveshare board documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.46)
- [ETA6098 V1.1 manufacturer datasheet](https://www.eta-semi.com/wp-content/uploads/2022/03/ETA6098_V1.1.pdf)
- [MPS MP1605](https://www.monolithicpower.com/en/products/power-management/switching-converters-controllers/mp1605.html)
- [NS8002 manufacturer datasheet, hosted copy](https://datasheet4u.com/pdf/737821/NS8002.pdf)
- [TI PCM5101A](https://www.ti.com/product/PCM5101A)
- [ESP-IDF v5.5.1 Sleep Modes](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/sleep_modes.html)

## 02.2 — Battery & Charging

**Status:** Design direction agreed 2027-01-01. Exact battery, usable capacity, autonomy target, charge profile, charging circuit and physical fit are not yet approved/qualified. Wireless charging is a high-priority desired function, not an unconditional Release acceptance requirement.

### Agreed design direction

- Select a protected 1S Li-ion polymer pouch pack from scratch: nominal 3.7 V, 4.2 V charge voltage, documented charge/discharge limits, cell protection against overcharge, overdischarge, overcurrent and short circuit. Provide temperature-limit control appropriate to the pack; the MCU die and charger die temperatures do not represent the cell temperature.
- Study 1000–1500 mAh and favour a round pack for efficient packaging. Preserve safe clearances, protect the pouch against compression, puncture and the rotary mechanism, and allow service replacement. The range is for packaging studies, not a final capacity requirement.
- Preserve the native USB-C service/charging path. Treat wireless charging as a high-priority design objective; reserve space in the enclosure from the outset. Qi receiver and docking geometry are candidates, not selected components.

### Battery candidates — no purchase or electrical approval

| Model | Form / nominal size | Capacity | Max charge | Max continuous discharge | PCM | Mass |
|---|---|---:|---:|---:|---|---:|
| [LPR604543](https://www.lipobattery.us/round-lipo-battery-lpr604543-3-7v-1050mah-3-89wh-with-protection-circuit-and-wires-30mm/) | Round Ø45 × 6 mm | 1050 mAh | 525 mA | 1050 mA | Yes | 21 g |
| [LPR755040](https://www.lipobattery.us/round-lipo-battery-lpr755040-3-7v-1500mah-5-55wh-with-protection-circuit-and-wires-50mm/) | Round Ø50 × 7.5 mm | 1500 mAh | 750 mA | 1500 mA | Yes | 30 g |
| [LP803040](https://www.li-polymer-battery.com/wp-content/uploads/2021/11/LP803040-1000mAh-datasheet.pdf) | Rectangular 40 × 30 × 8 mm | 1000 mAh | 500 mA | 1000 mA | Yes | ~20 g |

Manufacturer nominal dimensions exclude any unverified wire, PCM or assembly allowances. LPR604543 is the preferred packaging candidate (module cover Ø44.77 mm), not the approved battery. For LPR755040 the [manufacturer PDF](https://www.lipobatteries.net/wp-content/uploads/2021/03/Round-LPR755040.pdf) gives a conflicting Wh rating versus its product page; 3.7 V × 1.5 Ah gives nominal 5.55 Wh. Confirm current revision and all limits. The listed packs have no NTC as supplied; temperature protection remains open.

All three charge-current ratings are below the schematic's typical 2 A CC setting. **Do not connect them to the unqualified stock charging circuit.** Compare qualified high-charge-current packs, a compatible R8 current-setting change (investigate first), and a replacement charge controller if needed. Lowering CC alone is insufficient proof: ETA6098 datasheet lists 200 mA preconditioning and 130 mA termination; check the complete charge profile, voltage tolerances, connector, USB budget, cell limits and thermal behaviour before approval. No modification authorised.

### Autonomy and wireless charging

Illustrative available capacity 80% of nameplate (not measured) gives 840 / 1200 mAh for 1050 / 1500 mAh. At mean battery currents 10 / 25 / 50 / 100 / 200 mA, arithmetic endurance is respectively 84 / 33.6 / 16.8 / 8.4 / 4.2 h and 120 / 48 / 24 / 12 / 6 h. Actual usable capacity and duty cycle require measured evidence. Required typical-use autonomy is still open; do not assume one-day or multi-day target approved.

Wireless charging study: retain a non-metallic charging window if appropriate; reserve RX coil, shielding, receiver, wiring and tolerance space. Evaluate coupling/misalignment, metallic encoder and enclosure interaction, foreign-object detection, temperature at the cell and surface, source isolation (no USB backfeed), charging while operating and receiver standby loss. A 5 W-class receiver is a candidate class, not an approved rating: the nominal stock charge setting alone could demand ~8.4 W at 4.2 V, before board load and conversion losses. Do not equate receiver output with charge-current capability. Establish power path, thermal design, charge profile and measured performance before approval. A component's compatibility does not certify the assembled device.

References: [WPC — components and subsystems](https://www.wirelesspowerconsortium.com/knowledge-base/testing-and-certification/qi-components-and-subsystems/) · [TI 5 W Qi receiver evaluation reference](https://www.ti.com/tool/BQ51013CEVM) · [ETA6098 V1.1](https://www.eta-semi.com/wp-content/uploads/2022/03/ETA6098_V1.1.pdf).

## 02.3 — Power Control

**Status:** Behaviour approved. Implementation and hardware qualification pending. Timings are provisional.

### Power button

| Initial state | Action | Result |
|---|---|---|
| OFF | Hold ~2 s | Cold start into RVH Main |
| ACTIVE | Short press | SCREEN OFF |
| IDLE / SCREEN OFF / STANDBY | Short press | ACTIVE |
| DEEP SLEEP | Press | Wake on GPIO6 if qualified, check battery and restore context per FC-13 |
| Operating | Hold ~3 s | Power Menu |
| Operating | Hold ~10 s | Software restart request, no guarantee if the MCU hangs |

Power Menu offers Power Off, Restart, Deep Sleep and Cancel. Ordinary Power Off and Restart require swipe confirmation. Cancel restores the previous screen. A start or wake press must not trigger another action after boot.

### Startup and shutdown

Assert GPIO7 early, identify the startup reason and check voltage before applying full load. Follow FC-13 if power is insufficient. On normal cold start, initialise required components, load configuration, open RVH Main and refresh communications without replaying commands.

On shutdown, block new commands, bound the wait for pending operations, save required data, close microSD operations, stop radio and audio, blank the display and release GPIO7. Check key release. Use logical OFF while external power remains. The charging screen can operate separately from the main interface.

### Charging and Dock Mode

- Connecting power during use must preserve control. On removal continue on a healthy battery with sufficient voltage. In STANDBY show status briefly if connection is detected. Preserve FC-13 Deep Sleep wake policy.
- When connected from OFF, show dimmed charging status without opening the main interface. Charge completion must not start the remote. On removal from this state return to hardware OFF where supported.
- The agreed Dock Mode minimum is a dimmed charging status screen. Show available battery level with data quality. Distinguish external power, charging and charge completion. Use Unknown or N/A per FC-10 where evidence is unavailable. Clock, room temperature, device summary, night mode, brightness and display duration remain open.
- Qualify USB and future wireless paths separately for source and status detection, transitions under load, unintended commands, heating and display power. Consider the onboard charger and a dedicated wireless-path charger. Circuit selection remains open.

## 02.4 — Battery Monitoring

Basic diagnostics are sufficient. A small conservative error in the charge estimate is acceptable if it simply prompts earlier charging. FC-12 and FC-13 protection requirements remain in force.

- Use the onboard GPIO8 ADC. Check calibration and filtering under load. Show voltage in V in diagnostics, estimated percentage and a low battery warning in the UI.
- In Dock Mode show only supported status. External power alone does not confirm charging. Show Unknown for unreliable data without substituting zero.
- The baseline excludes a dedicated fuel gauge, current meter, power reporting and runtime prediction. Charging temperature protection remains in 02.2.
- Determine warning levels and protection thresholds during qualification. Never rely solely on estimated percentage for protection. Check readings against a reference, invalid ADC handling and warnings under HW-T18 and PM-T12. No measurements yet.

## 02.5 — Power States

Approved initial settings. All four adjustable thresholds run from the last user activity. Brightness values are UI settings. Physical measurements are pending.

| State | Condition | Brightness |
|---|---|---:|
| ACTIVE | User interaction | 100% |
| IDLE | 15 s | 25% |
| SCREEN OFF | 30 s | 0% |
| STANDBY | 2 min | 0% |
| DEEP SLEEP | 2 h or Critical Battery per FC-13 | 0% |
| OFF | Manual or protective shutdown per 02.3 and FC-13 | 0% |
| DOCK MODE | Idle while charging | 10% |

- Touch, intentional motion, a short Power press and rotation when an encoder is integrated return IDLE, SCREEN OFF and STANDBY to ACTIVE. IDLE follows the latest wake table. With the screen dark, the first touch or rotation only wakes the device and sends no command.
- Only Power may wake DEEP SLEEP if qualified. Radio traffic neither wakes the remote nor resets inactivity. OFF requires startup per 02.3.
- Sleep Timers, Wake on Motion, Wake on Touch, Keep Awake and Dock Brightness (including 0%) complement ACTIVE/IDLE brightness settings. Preserve an accessible wake path. Keep Awake temporarily inhibits inactivity sleep while retaining battery protection.
- Rotation wake is agreed for future integration. Qualify routing, approve the FC-05 input amendment and align FC-13 before implementation. Wake sources and endurance remain unverified.

## 02.6 — Hardware Qualification

The verification plan is agreed. Defer all new diagnostic programs until RVH hardware planning is complete. Then combine compatible checks in a shared probe. Obtain separate approval for implementation, Build, Flash and testing. Retain the [MCU Probe](../registers/MCU_Baseline.md) evidence and repeat accepted checks only with cause.

| Phase | Conditions and checks | Verification criterion |
|---|---|---|
| A | Stock board. Record GPIO6/7, GPIO8 ADC, brightness, Light Sleep and Deep Sleep, wake reason and time to UI readiness | Compare events with 02.5. Check allowed and excluded wake sources, no commands on wake and context restoration. USB cannot prove battery retention |
| B | Prepared bench. Compare ADC against a reference, check battery-only operation, USB/BAT transitions, OFF, voltages, mean and peak current per state, charging profile and heating | Check latch retention during startup and sleep, absence of unintended resets, data preservation on discharge and compliance with pack and circuit limits |
| C | Assembled prototype. Repeat the agreed usage profile, check false wakes, enclosure and cell temperatures and wireless charging if fitted | Compare results with agreed endurance, latency and thermal budgets. Check ring and misalignment effects on charging |

Cover HW-T03/04, HW-T11–18 and PM-T01–12 in [Appendix B](../../FUNCTIONAL_CONCEPT.md), including communications recovery and polling and synchronisation energy. Complete application-dependent checks during integration. Define numerical limits and conditions before testing. Record revision, firmware, source, load, method, measurements and deviations.

## 02.7 — Documentation

Chapter plan agreed. Phases A–C are NOT TESTED. Endurance, pack and charger selection, thresholds and physical qualification remain open. Planning completion does not establish implementation readiness.
