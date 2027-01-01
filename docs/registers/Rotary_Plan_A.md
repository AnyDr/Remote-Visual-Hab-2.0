# Plan A — handheld RVH with a mechanical rotary ring

**Stage II · Primary design study · 2027-01-01**  
[Project status](../../DEVELOPMENT_REQUIREMENTS.md) · [Plan B and donor drawings](Rotary_Plan_B.md) · [MCU evidence](MCU_Baseline.md)

## 1. Decision and scope

Keep the existing Waveshare ESP32-S3-Touch-LCD-1.46, 412 × 412 touchscreen and portable battery-powered form factor. Explore a stationary screen, fixed grip and independently rotating outer ring with passive mechanical detents. The user considers tactile clicks sufficient. A motor, FOC, active force feedback and a second MCU are outside this baseline. Design for use in the hand. Verify single-hand reach with a mock-up.

[Functional Concept V1.1](../../FUNCTIONAL_CONCEPT.md) FC-05 currently assigns all normal non-voice input to touch. Introducing rotation requires an agreed FC-05 amendment before implementation. Ring press, gestures and step mapping remain open. [Power states](../en/02_Power_Supply_and_Battery_Management.md#025--power-states) include rotation wake before Deep Sleep if integrated and qualified. Align FC-13 before implementation. No hardware modification, purchase or firmware change follows from this record.

## 2. Mechanical envelope and interfaces

| Item | Evidence and design consequence |
|---|---|
| [Waveshare without cover](https://docs.waveshare.com/assets/images/ESP32-S3-Touch-LCD-1.46-introduction-03-5a0dbb8ba67bca8e3272c33719112b68.webp) | Face 39.36 × 41.53 mm, overall depth 10.65 mm. The outline includes a lower projection. |
| [Waveshare with cover](https://docs.waveshare.com/assets/images/ESP32-S3-Touch-LCD-1.46-introduction-04-85b313338e33851b8f7b8b78faff02fe.webp) | Ø44.77 mm cover, Ø36.96 mm active area, 12.30 mm overall depth. Rear drawing shows three M2 mounts and 42.58 mm longitudinal extent including USB. Manufacturer reference dimensions. Confirm variant and actual envelope. |
| Packaging study | Ø55–60 mm, thickness 25–32 mm, visible rim roughly 5–7 mm and mass below 100 g were suggested for exploration only. Include cell, grip, fasteners, tolerances, cable bends and connector access in the stack-up. |
| [Waveshare interfaces](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.46) · [resource map](Legacy_Hardware_Audit.md) | GPIO43/44 are exposed UART0 candidates for A/B. Check console, ROM TX during reset, output contention with closed contacts, pull-ups, current, bounce and sleep states before wiring. Do not ground a potentially driven TX through an encoder. No pins assigned. |
| Preserved functions | Keep USB-C, power and service buttons, microSD, antenna clearance, microphone and speaker accessible. Keep all wiring stationary. Support rim loads independently of the glass, flex cable and PCB. |

## 3. Mechanisms to compare

| Candidate | Benefit | Main uncertainty |
|---|---|---|
| Large hollow incremental encoder, direct ring (EC5602-CC footprint in Plan B) | No gear backlash. May allow radial overlap with the electronics. | Obtaining the part, clear bore, installed height, detents and axial/radial load limits. |
| Small central hollow encoder (EC28A-C15H15P3) below the PCB | Fixed central support and cable passage. Published drawing and click characteristics in Plan B. | A 15 mm encoder plus a 12.30 mm covered module already gives 27.30 mm in a simple stack before battery and housing. Check nesting, rocking and button access. |
| EC11-type incremental encoder driven by internal gear | Familiar HoneyComb principle and printable parts. | Backlash, wear, click force and axial clearance. Example only: 48 ring teeth / 12 pinion teeth × 20 detents = 80 clicks per ring revolution, 4.5° per click and about 4× shaft torque at the ring before losses. Verify actual EC11 variant. |
| Magnetic sensing plus spring ball and profiled track | Adjustable pitch and click force. | Sensor current, magnet placement, track wear and matching physical detents to reported transitions. Reserve option. |
| Solid-shaft EC11 below a rotating cup | Simple direct coupling. | A closed cup obstructs stationary supports and wiring. Defer unless continuous rotation can be demonstrated without twisting conductors. |

## 4. Reference designs

- [Knobby](https://github.com/mattia-longobardo/Knobby/tree/bd7b4f501ff027ac9e53aa2a7967ae92062cc03a) uses a complete 1.28-inch rotary touchscreen module and adds a two-part M3-fastened enclosure, 1000 mAh LiPo, TP4056 module and MT3608 boost to 5 V. [FreeCAD enclosure STEP](https://github.com/mattia-longobardo/Knobby/blob/bd7b4f501ff027ac9e53aa2a7967ae92062cc03a/hardware/knobby-case.step) covers the case. The exact module supplier is unconfirmed. Its power circuit and claimed endurance do not qualify RVH.
- [Knobby ESPHome configuration](https://github.com/mattia-longobardo/Knobby/blob/bd7b4f501ff027ac9e53aa2a7967ae92062cc03a/knobby.yaml) uses GC9A01A, CST816, A/B GPIO45/42, switch 41, backlight 46, touch interrupt 5 and reset 13. [Elecrow 1.28 guide](https://www.elecrow.com/wiki/1.28_Arduino_LVGL_Rotary_Guide.html) and [encoder example](https://www.elecrow.com/wiki/1.28-Lesson03-Encoder_Brightness.html) support the identification as a likely CrowPanel or compatible OEM. Knobby uses one full cycle per click and limits synchronous logging. Verify cycles per detent for each candidate. GPIO45/42/41 already serve RVH LCD QSPI.
- [SmartKnob View](https://github.com/scottbez1/smartknob) · [Fusion model](https://a360.co/3BzkU0n) · [SuperDial](https://github.com/CharlieYu4994/superdial) · [Makerfabs](https://github.com/Makerfabs/MaTouch_Knob) illustrate stationary screens, cable routing and rotating shells. SuperDial provides four printed parts and a CNC STEP. Makerfabs provides a 3205B motor, smaller touch display and battery design.
- [SeedLabs](https://github.com/SeedLabs-it/smartknob-firmware), [handheld modification](https://github.com/LeonasAnony/smartknob_esp32-mini/tree/handheld), [NanoFOC](https://github.com/katbinaris/nanofoc_devkit) and [ESPP](https://esp-cpp.github.io/espp/haptics/bldc_haptics_example.html) document alternative interaction and motor-control approaches. Revisit only if passive feedback proves inadequate. Check licenses before reuse.

## 5. Checks before selection

1. Measure the actual Waveshare and compare cross-sections with both donor assemblies. Check an uninterrupted 360° turn, retention, finger clearance, connector insertion, free play and grip under lateral load.
2. Compare sourcing a bare encoder and knurled rim against a donor. Check material, detent torque, wear, noise, drop resistance and manufacturability. Record measured dimensions separately from CAD.
3. On an approved bench sample, count A/B edges, complete cycles and physical clicks in both directions. Check bounce, reversals, fast turns and simultaneous touch. Require no lost or extra UI steps in a defined test sequence.
4. Propose touch for selection and rotation for adjustment or catalogue navigation. Preserve FC-09 command limits and Receipt ACK semantics. A click indicates local input only. Test that wake, reset and reconnect cannot replay movement as a command.
5. During chapter 02, include worst-case closed-contact current and standby behaviour. Keep touch/motion wake before Deep Sleep and conditional power-key-only Deep Sleep wake until explicitly revised.

**Evidence level:** source and drawing review. No assembled prototype, electrical qualification, measured fit or autonomy result.
