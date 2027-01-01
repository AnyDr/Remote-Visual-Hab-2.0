# 03 — Display & Touch System

[RU](../ru/03_Display_and_Touch_System.md) · [EN](../en/03_Display_and_Touch_System.md) · [Power](02_Power_Supply_and_Battery_Management.md) · [Hardware audit](../registers/Legacy_Hardware_Audit.md)

## 03.1 — Graphics Design Principles

Approved for Waveshare 1.46″, SPD2010, 412 × 412. Maximise visual quality within measured resource and energy budgets. Allow gradients, anti-aliasing, alpha blending, shadows, quality typography, backgrounds and smooth transitions.

- Create screen objects on demand. Allow two screens temporarily during a transition. Release the previous screen and stop its animations afterwards. Keep device state, telemetry and settings independent of UI objects.
- Redraw changed regions and skip unchanged widgets. Precompute static effects where practical and bound cache size. Stop rendering and animations while the display is off.
- Preliminary targets are up to 60 FPS for transitions, 30–60 FPS for active control and up to 30 FPS for dynamic indicators. Static content and clocks refresh when displayed data changes. Actual performance is unmeasured.
- Compare RGB565, higher internal precision with dithered RGB565 output and higher wire depth if supported. Compare quality, frame time, memory and energy on identical scenes. Formats and buffers remain open.
- Review HW-F04 before driver reuse. HW-T03/04 follow hardware planning.

## 03.2 — Display Interface & DMA

RGB888 (24 bits per pixel) is the first test format. Target SPI2 QSPI at 80 MHz, asynchronous DMA, two buffers, changed-region updates and up to 60 FPS during animations. Evaluate TE on GPIO18. Clock stability, panel format, visual quality and frame rate await qualification.

At 412 × 412 an RGB888 frame holds 509,232 bytes. Four bits per clock at 80 MHz give an ideal 40 MB/s and a minimum 12.73 ms per frame before overhead. Retain RGB565 for comparison.

HW-F04. Return a buffer to the renderer only after on_color_trans_done confirms the entire transfer. Check error handling, tearing and stability. Profile render and transfer times separately, frame and update rates, area, bytes, missed deadlines and DMA errors. Section 03.3 covers buffer sizing and placement.

[SPD2010 driver](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/LCD_Driver/esp_lcd_spd2010/esp_lcd_spd2010.c) · [ESP-IDF 5.5.1 SPI LCD](https://github.com/espressif/esp-idf/blob/v5.5.1/components/esp_lcd/spi/esp_lcd_panel_io_spi.c)

## 03.3 — Graphics Memory & Buffers

Use partial rendering without a persistent full framebuffer. Allocate two aligned DMA buffers and descriptors in internal SRAM. Start with 32 RGB888 rows per buffer (412 × 32 × 3 = 39,552 bytes, 77.25 KiB per pair). Compare 16, 24 and 32 rows. Check alignment, temporary copies and DMA completion for partial regions. Additional layers and possible ARGB8888 conversion are outside this calculation.

Use PSRAM for large assets and temporary layers where suitable. Bound the cache, evict least recently used available assets and release transient objects after transitions. Under memory pressure reclaim cache, simplify effects and fall back to Flash assets while preserving control. Size the cache against the overall budget. Check peak memory, allocation failures and stability over repeated screen changes after hardware planning.

## 03.4 — Backlight Management

Use LEDC on GPIO5. Start qualification with 5 kHz PWM at 13 bits. Exclude an ambient light sensor. RTC Night Mode provides a configurable interval and brightness limits for ACTIVE and DOCK. The 23:00–07:00 interval is illustrative.

| Setting | Range | Default |
|---|---|---|
| ACTIVE | 1–100% | 100% |
| IDLE | 1–100%, capped at ACTIVE | 25% |
| DOCK | 0–100% | 10% |
| Smooth transitions | On/off | On |

Enable the backlight only after the first valid frame at startup and resume. Initial fade durations in ms are 300 at startup, 150 on wake and IDLE → ACTIVE, 800 for ACTIVE → IDLE, 500 for IDLE → SCREEN OFF and 500 on entering DOCK. Activity immediately interrupts dimming. Manual adjustment should respond without perceptible delay.

Use a perceived brightness lookup table. Gamma 2.2 is a comparison candidate. Qualify minimum stable output, DOCK readability, full off at 0%, flash-free startup and interrupted fades after hardware planning.

## 03.5 — Touch Controller

SPD2010, I²C SDA GPIO11 / SCL GPIO10, TP_INT GPIO4, TP_RST EXIO1. Legacy address 0x53. An interrupt triggers a read in task context. Avoid continuous idle polling. Allow supplementary polling during motion.

RVH recognises gestures. Single-finger input covers taps, double taps, long press, sustained hold, swipes, linear and circular drags. Follow FC-05 navigation. Hardware gestures and multi-touch remain exploratory.

Keep one gesture owner until release or cancellation. Priority descends from modal window to active control, local element, screen navigation and global navigation. Leaving the control does not transfer ownership. Hitboxes follow the geometry including arcs, with controlled expansion. Exclude decoration and hidden elements. Filter jitter, distinguish swipes from taps, suppress duplicates and unintended input during transitions. Consume the entire wake touch until release.

For HW-F03 validate lengths before reading, packet layout, point counts, coordinates and I²C results. Bound retries, handle stuck contacts and qualify touch recovery without restarting the device. Track status, I²C errors, invalid packets and recoveries. Developer Mode adds coordinates, point count, latency and hitbox overlays. HW-T03/04 remain pending.

## 03.6 — Display & Touch Power Management

Reliable, responsive touch wake takes priority before DEEP SLEEP. Prefer lighter sleep when deeper sleep saves little energy and noticeably delays interaction. See [power states and brightness](02_Power_Supply_and_Battery_Management.md), section 02.5.

- ACTIVE and IDLE keep LCD and touch active. Minimise redraws in IDLE. Update only changed data in DOCK.
- In SCREEN OFF and STANDBY blank the backlight and stop rendering. Compare A — LCD Sleep with low-power touch detection, B — Display OFF with active touch, C — active LCD with backlight off and active touch. Qualify GPIO4 in Light Sleep. Touch operation during LCD Sleep remains unverified.
- In DEEP SLEEP minimise LCD and touch power and exclude touch wake. Only Power may wake the unit per FC-13. Hardware OFF without external power removes the main rails.

Before sleep stop animations, drain DMA, save context, fade out, set the LCD mode and arm permitted wake sources. On wake identify the source and restore interfaces, LCD, touch and context. Restore networking in parallel. Enable backlight after the first valid frame. Suppress the wake gesture through release.

Provisional first-correct-image targets in ms are IDLE ≤50, SCREEN OFF ≤200, STANDBY ≤300, DEEP SLEEP ≤1500 and cold boot ≤2500. Measure time to target brightness separately. Under 02.6 check image retention, reinitialisation needs, board current, flashes, artefacts, false wakes and repeatability. Tests pending.

## 03.7 — Diagnostics & Hardware Qualification

Plan approved. All checks NOT TESTED. Defer probe implementation until hardware planning is complete. Combine with [02.6](02_Power_Supply_and_Battery_Management.md), HW-T03/04 and PM-T01/02/05/06/08/09/10. Reuse evidence under identical conditions.

Basic monitoring within each power state covers LCD and touch health, display mode, requested brightness, DMA and I²C errors and recoveries. Developer diagnostics cover FPS, frame, render and DMA timing, queue, timeouts, bytes, estimated QSPI use, memory and cache, touch points, latency, gesture and owner, wake latency and count. Independently switchable overlays show FPS, hitboxes, touch points and traces, dirty regions and object boundaries.

| ID | Checks |
|---|---|
| DSP-T01–03 | Initialisation and resolution, RGB565/666/888, gradients and transparency |
| DSP-T04–07 | QSPI 40/80 MHz, DMA 16/24/32 rows, full and partial updates, TE and tearing |
| DSP-T08–12 | PWM and gamma, accuracy to edges, multi-touch and hardware gestures, input latency, gesture conflicts |
| DSP-T13–15 | Current by mode, sleep/wake cycles, transfer and touch error recovery |
| DSP-T16–17 | Memory stability across screen changes, simultaneous graphics, radio, audio and microSD |

Provisional targets are 60 FPS in animations, ≥30 FPS in complex scenes and touch-to-visual ≤100 ms. Run 1000 sleep/wake cycles and 1000 screen changes. Zero unintended wake commands, unhandled DMA errors or uncontrolled resets. No sustained memory growth after warm-up. Agree scenes, conditions, methods and final criteria before testing.
