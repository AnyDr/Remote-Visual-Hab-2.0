# Legacy Hardware Audit — RVH 2.0

**Date:** 2026-12-13  
**Status:** Stage II initial source audit completed; board-level verification and detailed driver design remain open.

## 1. Sources and provenance

- Legacy repository: [AnyDr/Remote, master snapshot 9918c67](https://github.com/AnyDr/Remote/tree/9918c67838fc9df9f7fcf46844772d885f0863b2), tree bdbdadf2922ebd7bba40159dbb4afd39adc72ec2; 2754 tree entries, 43 files in main, 13 in docs. Tree retrieval was not truncated.
- Manufacturer reference: [Waveshare ESP-IDF Test, snapshot 119d787](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.46/tree/119d787ed8361a0d4764fce58e34b74e658adc66/examples/esp-idf/ESP32-S3-Touch-LCD-1.46-Test).
- [Manufacturer schematic](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.46/blob/119d787ed8361a0d4764fce58e34b74e658adc66/hardware/schematic/ESP32-S3-Touch-LCD-1.46-Schematic.pdf), [board documentation](https://docs.waveshare.com/ESP32-S3-Touch-LCD-1.46).
- Legacy docs contain project documentation rather than original schematic/datasheet PDFs. Retrieve primary component datasheets during the relevant Stage II chapters.
- [Measured MCU baseline](MCU_Baseline.md) is the evidence for the physical controller. Legacy source settings are not measurements or approved Release Build settings.

Git blob comparisons confirmed identical files at the two snapshots:

| Path under main/ | Result |
|---|---|
| LCD_Driver (including esp_lcd_spd2010) | Identical |
| Touch_Driver | Identical |
| LVGL_Driver | Identical |
| I2C_Driver | Identical |
| EXIO/TCA9554PWR | Identical |
| QMI8658 | Identical |
| PCF85063 | Identical |
| BAT_Driver | Identical |
| PWR_Key | Identical |
| Audio_Driver/PCM5101 | Identical |
| MIC_Driver/MIC_Speech | Identical |
| SD_Card/SD_MMC | Identical |
| LVGL_UI (Example and Music) | Identical |
| Wireless/Wireless.h | Identical |
| Wireless/Wireless.c | Modified |
| idf_component.yml | Identical |

Root CMakeLists.txt, partitions.csv and sdkconfig.defaults also matched. main/CMakeLists.txt and Kconfig.projbuild differed. Our application code, j_espnow_* and UI-specific modules require a separate legacy architecture review. Matching Git blobs prove identical content, not authorship history or production suitability.

| Dependency | Legacy locked version | Matching files |
|---|---|---:|
| LVGL | 8.3.11 | 1178 |
| ESP-SR | 1.9.4 | 344 |
| ESP-DSP | 1.4.12 | 520 |
| ESP Audio Player | 1.0.7 | 18 |
| ESP LibHelix MP3 | 1.0.3 | 76 |
| **Total matching dependency files** | | **2136** |

Each dependency has one additional legacy file outside the matching path set. ESP-IDF version in dependencies.lock: 5.5.1. No automatic version selection for RVH 2.0.

## 2. Preliminary hardware resource map

The following settings are extracted from legacy driver headers/implementation. Additional board routing and component part numbers are preliminary results of the prior schematic review; verify against the exact physical board and primary sources before assigning pins or driving outputs.

| Resource | Component / function | Legacy setting / preliminary routing |
|---|---|---|
| SoC | ESP32-S3R8 (manufacturer specification) | Physical ESP32-S3 rev v0.2 confirmed |
| MSPI | Flash / PSRAM | 16 MiB Winbond Flash, 8 MiB Octal PSRAM confirmed; Flash DIO 80 MHz and PSRAM 80 MHz in probe |
| I2C0 | Shared bus | SCL GPIO10, SDA GPIO11, 400 kHz, legacy timeout 1000 ms |
| I2C0 | TCA9554PWR | 7-bit address 0x20 |
| I2C0 | PCF85063 RTC | 0x51; RTC INT GPIO9 (preliminary routing) |
| I2C0 | SPD2010 touch | 0x53; INT GPIO4; reset EXIO1 |
| I2C0 | QMI8658 IMU | 0x6B selected by legacy driver; INT1 EXIO5 and INT2 EXIO4 (preliminary routing) |
| SPI2 | SPD2010 LCD QSPI | CLK GPIO40, CS GPIO21, D0 GPIO46, D1 GPIO45, D2 GPIO42, D3 GPIO41; TE GPIO18; reset EXIO2 |
| LEDC | LCD backlight | GPIO5 active HIGH; timer 0 / channel 0, 5 kHz, 13-bit configured |
| SDMMC | microSD | CLK GPIO14, CMD GPIO17, D0 GPIO16; 1-bit; D3/CS via EXIO3 is preliminary routing; verify actual use because the header also defines CONFIG_SD_Card_D3=21 |
| I2S0 | PCM5101 audio output | BCLK GPIO48, WS GPIO38, DOUT GPIO47; initial 44.1 kHz, 16-bit stereo |
| I2S1 | Digital microphone | BCLK GPIO15, WS GPIO2, DIN GPIO39; 16 kHz, 32-bit mono right slot |
| ADC1 | Battery voltage | Channel 7 / GPIO8, 12 dB attenuation; divider factor 3 and legacy correction 0.990476 (not calibrated on this unit) |
| GPIO | Power key / power latch | GPIO6 active LOW; GPIO7 BAT_Control; hold during sleep and boot not tested |
| USB | Native USB | GPIO19/20; probe monitor via USB Serial/JTAG |
| GPIO | Boot / service | GPIO0 BOOT; GPIO43/44 UART0 candidates |
| GPIO | Unallocated candidates | GPIO1/3/12/13; GPIO3 strapping; physical availability unverified |
| EXIO | Unallocated candidates | EXIO6/7/8; physical availability unverified |

Board part-number candidates from prior schematic review: W25Q128JVSIQ, QMI8658C, PCF85063ATL, PCM5101A, NS8002 audio amplifier, MSM261S4030H0R microphone, ETA6098 charging controller, MP1605 converter. Verify exact suffix, power rails, battery circuit, charger/protection, RTC backup supply and revision before design. JEDEC ID alone does not establish exact Flash suffix. No evidence yet of a hardware fuel gauge or battery current sensor.

Legacy display: 412 × 412, RGB565, QSPI mode 0, configured clock 80 MHz, queue depth 10, automatic DMA, max transfer setting 2048 B. Full frame 339488 B (331.53 KiB); two frames 678976 B (663.06 KiB). LVGL buffers: floor(412×412/20)=8487 pixels each, 16974 B each, 33948 B total, allocated in PSRAM; LVGL tick 2 ms. The flush aligns X to multiples of four pixels. TE is defined but its use is not established by this audit. Actual bandwidth, buffering requirements and frame rate remain to be measured.

Touch driver reads up to five points but LVGL forwards only the first. Old path polls I2C, not qualified interrupt-based input. IMU defaults: ±4 g, ±64 deg/s, ODR enum normal_8000 for both sensors; verify actual rate against datasheet. No qualified motion wake. RTC supports date/time and alarm functions; old driver uses year offset 1970. Audio player supports WAV/MP3; the legacy application has music and local speech recognition functionality not required by the approved initial RVH scope. SD uses FAT at /sdcard, max_files=5, 16 KiB allocation unit for formatting; legacy default SDMMC clock, not a measured transfer speed.

Legacy configuration: CPU 240 MHz, Octal PSRAM 80 MHz, FreeRTOS 100 Hz, LVGL RGB565 and 48 KiB pool, Wi-Fi task Core 0, software coexistence enabled. Legacy/probe partition table: NVS 24 KiB at 0x9000; factory 3 MiB at 0x10000; flash_test 528 KiB at 0x310000; speech model 5900 KiB at 0x394000. No new partition layout approved.

## 3. Driver findings and follow-up register

All findings remain OPEN. Static source observations are not proof that a failure occurred on the physical unit. Preserve the hardware protocol and initialization knowledge; do not copy unsafe reference behavior. No patch or runtime qualification has been performed.

| ID | Severity / nature | Evidence and consequence | Follow-up |
|---|---|---|---|
| HW-F01 | High, conditional electrical risk | EXIO_Init calls TCA9554PWR_Init(0x00), configuring all expander pins as outputs. If the preliminary IMU INT routing is confirmed and the IMU drives those nets, outputs may contend. | Confirm routing and reset states; configure EXIO4/5 as inputs before enabling IMU interrupts; verify safe output latch/direction sequencing. |
| HW-F02 | High, confirmed code defect | Mode_EXIO ignores State and ORs the selected bit into the configuration register; it cannot switch that bit back to output. Read_REG/Write_REG also discard I2C transaction status. | Validate direction and pin range, return meaningful errors, serialize read-modify-write with one owner. |
| HW-F03 | High, confirmed missing bounds/error handling | Touch read_tp_hdp uses a 64-byte buffer with device-supplied read_len; Read_HDP_REMAIN_DATA uses a 32-byte buffer with next_packet_len; packet indexing/count and retry loop lack sufficient validation/bounds. I2C return codes ignored. | Validate lengths, counts, coordinates, packet format and timeouts before use; bound retries; distinguish I2C fault from release; regression-test touch/navigation conflicts. |
| HW-F04 | High, buffer-lifetime risk | LVGL flush immediately calls lv_disp_flush_ready after draw_bitmap; panel uses esp_lcd_panel_io_tx_color, on_color_trans_done=NULL. Potential asynchronous DMA reuse before completion. | Verify IDF contract, DMA-capable allocation, actual transfer completion and error paths; qualify flush ownership and throughput. |
| HW-F05 | High, confirmed destructive configuration | SD_Init sets format_if_mount_failed=true. Mount failure can trigger formatting and data loss. | Disable automatic formatting; explicit authorization for any destructive operation; test absence/failure/removal without disabling core functions. |
| HW-F06 | Open, power-management gap | PWR_Key Fall_Asleep and Restart are empty; Shutdown drives GPIO7 LOW. Long_Press counts loop iterations, not a documented real-time unit. | Audit battery latch, startup and USB behavior, safe shutdown; implement only approved FC-13 behavior after qualification. |
| HW-F07 | Open, battery-measurement gap | BAT_Get_Volts uses one ADC read, ignores read return code, relies on calibration and legacy correction factor; no validity or SoC contract. | Verify divider, attenuation/calibration and reference measurements; filtering, status and charge estimation; assess charger status and protection. |
| HW-F08 | Open, RTC validity gap | PCF85063_Read_Time masks bit 7 of seconds without exposing oscillator-stop validity; year offset 1970. | Verify oscillator-stop flag, date validity, backup supply, drift and time retention. |
| HW-F09 | Open, scope/resource risk | Audio driver allocates TX/RX on I2S0, mute callback only logs; music UI and ESP-SR models are present. | Qualify audio input/output separately, select minimal playback pipeline and verify actual mute/power behavior; local speech recognition not justified by current scope. |

Evidence files in the pinned legacy snapshot: [EXIO](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/EXIO/TCA9554PWR.c), [Touch](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/Touch_Driver/Touch_SPD2010.c), [LVGL](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/LVGL_Driver/LVGL_Driver.c), [LCD](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/LCD_Driver/Display_SPD2010.c), [SD](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/SD_Card/SD_MMC.c), [Power](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/PWR_Key/PWR_Key.c), [Battery](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/BAT_Driver/BAT_Driver.c), [RTC](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/PCF85063/PCF85063.c), [Audio](https://github.com/AnyDr/Remote/blob/9918c67838fc9df9f7fcf46844772d885f0863b2/main/Audio_Driver/PCM5101.c).

## 4. Reuse recommendations — not implementation decisions

Retain manufacturer panel initialization sequences, touch protocol and pin/bus knowledge; adapt LCD, I2C, RTC, IMU, audio and storage drivers after review. Correct expander direction/error handling, touch bounds, display DMA synchronization and SD destructive defaults. Develop power management and battery measurement logic against the verified board. Exclude music-demo UI; evaluate audio player/decoder independently, ESP-SR/DSP only if practical need is established. Review licensing and component versions before reuse. No legacy application or library imported into RVH 2.0.

## 5. Continuation

Next chapter: 02 — Power Supply & Battery Management. Determine actual power topology, battery chemistry/capacity/protection, ETA6098/MP1605 and latch behavior, USB and charging conditions, rail control, ADC validity, safe voltage thresholds and power-mode feasibility. The revised FC-13 is the source of truth: ACTIVE → IDLE → SCREEN OFF → STANDBY → DEEP SLEEP, plus OFF; Touch/IMU before Deep Sleep, Power Key only in Deep Sleep. Actual currents, wake-up behavior, power-hold logic and thresholds remain NOT TESTED. Investigate ULP only if simpler standby strategies fail the measured budget.

Combine remaining MCU and peripheral qualification where practical; no new flash/erase or hardware modification authorized by this audit. The old application is no longer the firmware on the tested unit; MCU Probe ran successfully. Do not assume the temporary local project was deleted. No further test build is required before the next design discussion.
