# Remote Visual Hab 2.0 — starting again

## 12 December 2026 · What should happen when we pick it up?

### DEC-001 — Start with the person using the remote

The previous remote could already talk to lamps. We wanted to pick up the new one, see which devices were reachable and use the touchscreen without wondering whether an old value was still current. We kept [the old remote](https://github.com/AnyDr/Remote) as evidence and wrote a fresh [functional concept](FUNCTIONAL_CONCEPT.md) before choosing what to reuse (15c2ed2).

A device can answer a short check while the remote still has stale settings. We therefore separated contact from synchronisation. This was especially important after sleep.

## 13 December · Check the board we actually have

### DEC-002 — Separate everyday standby from deep sleep

We wanted touch and movement to wake the remote during ordinary use. Leaving every peripheral awake would work against the battery goal. We separated the inactivity stages and left the deepest wake path subject to the board wiring (68ba138). A power button is useful there only if the existing hardware supports it.

The [MCU probe](docs/registers/MCU_Baseline.md) booted once with ESP-IDF 5.5.1 and reported an ESP32-S3 with 16 MB flash. It ran without the application peripheral drivers. That gave us a baseline for comparing the old sources with the board (e78e39b). Wake behaviour, battery life and the final memory budget still need evidence from the integrated device.

---

The initial review on 20 December 2026 covers the evidence available so far. Earlier costs and hours remain incomplete.

## 1 January 2027 · A rotary control for handheld use

### DEC-003 — Keep the Waveshare screen and investigate mechanical clicks

The user wanted the feel of a physical dial while retaining the portable remote and its 412 × 412 touchscreen. Mechanical clicks were sufficient, so [Plan A](docs/registers/Rotary_Plan_A.md) explores a passive ring without a motor controller. The [CrowPanel 1.46 fallback](docs/registers/Rotary_Plan_B.md) became Plan B. The larger 2.1-inch reference actually uses a smaller encoder. Board files identify both footprints, but donor fit and tactile feel still need physical evidence. FC-05 needs review before rotary input is implemented. Power design continues in parallel.

### DEC-004 — Retain the power circuit, distinguish sleep from power-off

The [power architecture review](docs/en/02_Power_Supply_and_Battery_Management.md) found the ETA6098 set nominally to 2 A by R8 and several possible persistent loads, including the transistor latch, power LED and amplifier. We kept the existing power architecture and its power key, with the FC-13 sleep policy intact. Deep Sleep is not a hardware disconnect. Charging compatibility and actual consumption must be measured before modifying the board. The battery will be selected from scratch in 02.2. No firmware or hardware test has been performed for this decision.

### DEC-005 — Make wireless charging a high-priority design objective

Round pouch packs appeared to fit the portable rotary enclosure, notably a 45 mm by 6 mm candidate. The [battery study](docs/en/02_Power_Supply_and_Battery_Management.md#022--battery--charging) records protected 1S candidates in the 1000–1500 mAh study range, but their charge-current limits are below the stock ETA6098 setting. The user emphasised wireless charging as highly desirable for everyday convenience. Reserve enclosure space for that option now; no receiver, pack, charge-circuit modification, measured endurance or certification has been approved. The autonomy target remains to be determined.

### DEC-006 — Show charging status at low brightness

The user approved the [power controls](docs/en/02_Power_Supply_and_Battery_Management.md#023--power-control) and a dim charging screen. The remote can stay logically off while external power keeps the board alive. The next design question is which charging states the hardware can reliably identify. No charge circuit or final button timings were selected.

### DEC-007 — Keep battery diagnostics simple

An earlier recharge is acceptable if the displayed estimate is conservative. [Battery monitoring](docs/en/02_Power_Supply_and_Battery_Management.md#024--battery-monitoring) uses the onboard ADC as the design baseline. We left dedicated gauging and runtime prediction out of scope while retaining independent protection requirements. Measurement accuracy remains unverified.

### DEC-008 — Set adjustable inactivity thresholds

The [power states](docs/en/02_Power_Supply_and_Battery_Management.md#025--power-states) use a single inactivity clock. The latest wake table takes precedence for a short Power press in IDLE. The first touch or rotation on a dark screen must not send a command. Wake behaviour and energy use await qualification.

### DEC-009 — Schedule diagnostic programs after hardware planning

Display, touch, motion and power checks share hardware. We agreed to finish hardware planning before writing new probes and to combine compatible checks. The [qualification plan](docs/en/02_Power_Supply_and_Battery_Management.md#026--hardware-qualification) separates stock-board, bench and assembled prototype evidence. No new tests ran.

### DEC-010 — Spend rendering time on visible content

The [graphics principles](docs/en/03_Display_and_Touch_System.md) prioritise visual quality while limiting rendering to active screens and brief transitions. Colour depth and achievable frame rates await comparison on hardware.

### DEC-011 — Test RGB888 first

For [display transfers](docs/en/03_Display_and_Touch_System.md#032--display-interface--dma), the user prioritised colour quality. The ideal bus budget supports a 60 FPS trial. Panel support, throughput and energy remain unmeasured. Keep buffers owned by DMA until transfer completion.

### DEC-012 — Start with two partial RGB888 buffers

The [buffer plan](docs/en/03_Display_and_Touch_System.md#033--graphics-memory--buffers) starts at 32 rows per buffer to limit internal SRAM use. Compare smaller buffers after hardware planning. The integrated memory budget remains open.

### DEC-013 — Schedule night brightness using the RTC

The user excluded an ambient light sensor. [Backlight management](docs/en/03_Display_and_Touch_System.md#034--backlight-management) uses separate brightness settings and interruptible fades. Low-level visibility and timing await qualification.

### DEC-014 — Keep gesture ownership through release

The [touch design](docs/en/03_Display_and_Touch_System.md#035--touch-controller) keeps a drag with its original control so it cannot turn into navigation. Consume wake touches through release. Legacy packet handling still needs correction and qualification.

### DEC-015 — Preserve touch wake before Deep Sleep

The [display power plan](docs/en/03_Display_and_Touch_System.md#036--display--touch-power-management) compares three panel modes because touch availability during LCD Sleep is unverified. First-image timing and the backlight ramp will be measured separately during power qualification.

### DEC-016 — Share display and power test evidence

The [display qualification plan](docs/en/03_Display_and_Touch_System.md#037--diagnostics--hardware-qualification) reuses sleep and wake measurements under matching conditions. Performance and endurance targets remain provisional. Hardware tests are pending.

### DEC-017 — Keep motion effects independent of wake detection

[Motion and orientation](docs/en/04_Motion_and_Orientation_System.md) includes optional auto-rotation, face-down blanking and decorative parallax. Disabling rotation must remove its workload while preserving pickup detection. The expander wake path remains unverified.

## 1 January 2027 · Session checkpoint

The rotary study, power plan, display and touch plan and initial IMU decisions are documented through fb52c5e. The user confirmed seven hours for this date in the project Worklog. No purchases were reported. No new firmware or hardware tests were run.

Resume [hardware planning](DEVELOPMENT_REQUIREMENTS.md) after 04.2 with motion filtering, wake routing, diagnostics and qualification criteria, then audio. Chapters 05–14 lead to the integrated resource review, BOM and test matrix. New probe programs wait until hardware planning is complete.
