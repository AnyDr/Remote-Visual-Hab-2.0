# Plan B — Elecrow CrowPanel 1.46-inch Rotary Display

**Stage II · Named fallback · 2027-01-01**  
[Plan A](Rotary_Plan_A.md) · [Project status](../../DEVELOPMENT_REQUIREMENTS.md) · [Functional concept](../../FUNCTIONAL_CONCEPT.md)

## 1. Decision boundary

The fallback is the **Elecrow CrowPanel 1.46-inch DHR55146D**. First evaluate the rim, encoder and supports as a donor or mechanical reference for the handheld Waveshare design. Using the entire Elecrow module would change the approved display and board. That requires a separate decision and a peripheral, power, firmware and UI review. Neither the 1.28-inch nor the 2.1-inch version is the selected fallback.

## 2. Family comparison

Manufacturer sources: [family comparison](https://www.elecrow.com/esp32-display-series-hmi-touch-screen.html) · [1.28](https://www.elecrow.com/crowpanel-1-28inch-hmi-esp32-rotary-display-240-240-ips-round-touch-knob-screen.html) · [1.46](https://www.elecrow.com/crowpanel-1-46inch-hmi-esp32-rotary-display-360-360-ips-round-touch-knob-screen.html) · [2.1](https://www.elecrow.com/crowpanel-2-1inch-hmi-esp32-rotary-display-480-480-ips-round-touch-knob-screen.html).

| Published parameter | 1.28-inch | 1.46-inch — Plan B | 2.1-inch |
|---|---|---|---|
| SKU | DHE38128D | DHR55146D | DHE03921D |
| IPS capacitive display | 240 × 240, GC9A01 | 360 × 360, JD9855 | 480 × 480, ST7701S |
| Envelope, mm | 48 × 48 × 33 | 60 × 60 × 27.5 | 79 × 79 × 30 |
| Net mass | 50 g | 60 g | 80 g |
| Shell materials | Aluminium alloy, plastic, acrylic | Plastic, acrylic | Plastic, acrylic |
| Indicators | Power and ambient | Power and ambient | Power |

Common published platform: ESP32-S3R8 up to 240 MHz, 8 MB PSRAM, 16 MB Flash, Wi-Fi/BLE, rotary input and press, UART, I²C and 12-pin 0.5 mm FPC. Check exact revision and supply connectors before wiring. A 5 V input does not establish a safe battery charging path. The table describes complete units. Individual rim material, donor mass and usable bore remain unverified.

## 3. DHR55146D evidence

[Elecrow wiki](https://www.elecrow.com/wiki/CrowPanel_1.46-inch-HMI_ESP32_Rotary_Display_360x360_IPS_Round_Touch_Knob_Screen.html) · [Assembly STEP](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/3D%20file/1.46_Rotary_Display_asm_1_asm.stp) · [Base plate STEP](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/3D%20file/CrowPanel%201.46inch-HMI%20ESP32%20Rotary%20Display%28Base%20Plate%29.stp) · [Panel datasheet](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/Datasheet/P146B001-IPS-CTP-V2%20.pdf) · [Eagle PCB V1.0](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/Eagle_SCH%26PCB/ESP32%20Display-1.46-V1.0.brd) · [Schematic PDF](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/Eagle_SCH%26PCB/ESP32%20Display-1.46-V1.0.pdf) · [Eagle schematic](https://github.com/Elecrow-RD/CrowPanel-1.46inch-HMI-ESP32-Rotary-Display/blob/67bd5959f2fed1d1ca54aac636f1564dd148b311/Eagle_SCH%26PCB/ESP32%20Display-1.46-V1.0.sch)

- PCB element U$61 has value and package EC5602-CC. Pads 8/9/10 connect to GPIO45/GND/GPIO42. Separate K112 (SW-66-2P) connects GPIO41 to ground. Electrical separation does not prove that the press mechanism can be removed without affecting retention.
- Footprint circles of radius 28.3 and 23.5 mm correspond to Ø56.6 and Ø47 mm. Three Ø3.9 mm holes lie on the Ø47 mm pitch circle at 120° spacing. These are PCB features. Do not equate any circle with a guaranteed free bore.
- The assembly STEP contains cylindrical surfaces including Ø60, 56.6, 51.2, 49, 47.2, 40.7, 40.4 and 36 mm. They occur on different bodies and planes. Inspect concentric sections and tolerance stacks in Fusion before drawing conclusions. A Ø44.77 mm Waveshare cover may sit above a smaller opening if the support, PCB and cables clear it.
- No verified EC5602-CC manufacturer datasheet, independent supply, pulse count, detent count, torque, service life or allowable shaft loading found in the reviewed material. Confirm the fitted revision and markings. Check whether contacts depend on copper features on the donor PCB before attempting separation.

## 4. DHE03921D comparison and smaller encoder

[Elecrow wiki](https://www.elecrow.com/wiki/CrowPanel_2.1inch-HMI_ESP32_Rotary_Display_480_IPS_Round_Touch_Knob_Screen.html) · [Official assembly video](https://www.youtube.com/watch?v=SPHrUnS3Py0) · [Assembly STEP](https://github.com/Elecrow-RD/CrowPanel-2.1inch-HMI-ESP32-Rotary-Display-480-480-IPS-Round-Touch-Knob-Screen/blob/57c05b482146c64f776018ce4cea9263827d8712/3D%20file/00-irad-21.stp) · [Eagle PCB V1.0](https://github.com/Elecrow-RD/CrowPanel-2.1inch-HMI-ESP32-Rotary-Display-480-480-IPS-Round-Touch-Knob-Screen/blob/57c05b482146c64f776018ce4cea9263827d8712/Eagle_SCH%26PCB/ESP32_Display_2.1%28K%29_Main_V1.0.brd) · [Schematic PDF](https://github.com/Elecrow-RD/CrowPanel-2.1inch-HMI-ESP32-Rotary-Display-480-480-IPS-Round-Touch-Knob-Screen/blob/57c05b482146c64f776018ce4cea9263827d8712/Eagle_SCH%26PCB/ESP32_Display_2.1%28K%29_Main_V1.0.pdf) · [Eagle schematic](https://github.com/Elecrow-RD/CrowPanel-2.1inch-HMI-ESP32-Rotary-Display-480-480-IPS-Round-Touch-Knob-Screen/blob/57c05b482146c64f776018ce4cea9263827d8712/Eagle_SCH%26PCB/ESP32_Display_2.1%28K%29_Main_V1.0.sch) · [EC28A drawing and specification](https://github.com/Elecrow-RD/CrowPanel-2.1inch-HMI-ESP32-Rotary-Display-480-480-IPS-Round-Touch-Knob-Screen/blob/57c05b482146c64f776018ce4cea9263827d8712/Datasheet/EC28A%20C15H15P3-.pdf)

The larger housing uses a smaller central encoder. PCB J1 is EC28A-C15H15P3, pins 1/2/3 on GPIO42/GND/GPIO4. K112 is a separate ENCODER_SW contact. Do not copy the 1.46 pin map.

| EC28A-001 Rev A0, Shenzhen Yisheng Electronic Technology | Drawing / specification |
|---|---|
| Envelope | Ø28 mm nominal, 29.5 mm reference width, 15 mm height, Ø17 mm central feature |
| Output | 15 pulses per revolution, 30 detents at 12° ± 2° for detented execution |
| Detent torque | 5–25 mN·m |
| Rotation endurance test | 30,000 ± 200 revolutions under specified conditions |
| Operating temperature | −30 to +80 °C |

The English scope mentions 35 mm despite the EC28 drawing. Use the dimensioned drawing and verify the actual part. Confirm the detented execution and measure its waveform. The central passage could accommodate fixed wiring or a support. The complete Waveshare module cannot pass through Ø17 mm.

## 5. Outstanding evidence and decision gate

- [FCC AP05 internal photos, exhibit 9018741](https://fccid.io/2BDNA-AP05/Internal-Photos/Internal-Photos-9018741) · [filing index](https://fccid.io/2BDNA-AP05). Three-page exhibit identified. Photographs and exact variant have not been verified. No complete independent teardown confirming removable rings was found.
- Compare the two STEP assemblies against the actual RVH module. Measure the minimum passage at each axial plane, fixed support, bearing surfaces, axial travel, stops, FPC routing and access to USB-C, power key, microSD and acoustic ports. Check whether adhesive, clips or PCB contacts prevent non-destructive reuse.
- Carry forward only a combination that preserves the handheld use case and passes the [Plan A checks](Rotary_Plan_A.md). If a complete board substitution is proposed, explicitly review 360 × 360 versus 412 × 412, IMU, RTC, audio, storage, radio, wake sources and battery management first.

**Status:** repository and drawing inspection only. No purchase, physical disassembly, fit test or board substitution recorded.
