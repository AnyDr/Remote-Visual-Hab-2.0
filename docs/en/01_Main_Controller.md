# 01 — Main Controller

**Status:** approved design principles; initial hardware qualification partially completed. Not a description of a finished firmware.

[Functional Concept](../../FUNCTIONAL_CONCEPT.md) · [Measured baseline and evidence](../registers/MCU_Baseline.md) · [Legacy driver audit and resource map](../registers/Legacy_Hardware_Audit.md) · [Русский](../ru/01_Main_Controller.md)

## 1. Platform and scope

Waveshare ESP32-S3-Touch-LCD-1.46, ESP32-S3R8 according to the manufacturer's documentation. The physical unit confirmed ESP32-S3 rev v0.2, two cores, 16 MiB Flash (Winbond JEDEC 0xEF4018), and 8 MiB Octal PSRAM. Exact Flash part suffix and physical board revision require verification. Probe configuration: CPU 240 MHz, Flash DIO 80 MHz, PSRAM 80 MHz, ESP-IDF 5.5.1, FreeRTOS tick 100 Hz. These are not approved Release Build frequencies or parameters.

## 2. Approved decisions MCU-01–MCU-10

| ID | Decision |
|---|---|
| MCU-01 | Use both cores; initial grouping: Core 0 — communications, Backend and system/power/diagnostic management; Core 1 — UI, LVGL, display and input. Task set, audio and Storage affinity, priorities to be determined after load analysis |
| MCU-02 | Internal SRAM — critical data, stacks, IPC, DMA descriptors; PSRAM — large graphics buffers, catalogues, temporary and audio data as required; RTC SRAM — sleep context; Flash/microSD according to FC-14 |
| MCU-03 | DMA for LCD QSPI and I²S; SDMMC via standard driver. Verify DMA/PSRAM constraints, buffer lifetime and concurrent load. Do not assign channels manually without justification |
| MCU-04 | Investigate DFS (80/160/240 MHz as candidates) using execution time and energy for equivalent workloads, not current alone |
| MCU-05 | Internal temperature sensor: initial range −10…+80 °C, die temperature, current/maximum and thermal diagnostics; thresholds and range suitability after testing |
| MCU-06 | Investigate ULP only with measurable benefit; hardware RTC I²C does not match the existing GPIO10/11 routing, software I²C is a candidate, not an approved implementation. Revised FC-13 does not require ULP for DEEP SLEEP wake-up |
| MCU-07 | IWDT/TWDT, reset reason, stack/heap/progress monitoring and core load; derive timeouts from requirements and measurements, do not automatically inherit HoneyComb settings |
| MCU-08 | Use only peripherals with practical purpose; verify availability and purpose of all components (DR-001) |
| MCU-09 | Keep unused GPIO in reserve; confirm physical accessibility, strapping and board constraints |
| MCU-10 | Mandatory hardware qualification; distinguish static review, Build, runtime and physical measurements |

## 3. Hardware resources

Preliminary allocation based on Waveshare materials and the legacy remote, subject to verification in the relevant chapters: SPI0/1 — memory; SPI2 — LCD QSPI; I²C0 — Touch, IMU, RTC, EXIO; I²S0 — audio output; I²S1 — microphone (qualify); SDMMC — microSD; LEDC — backlight; ADC1 — battery voltage; USB Serial/JTAG — flashing and diagnostics; UART0 — service interface candidate; Wi-Fi — ESP-NOW; BLE implement/verify, disabled in normal operation; internal temperature sensor, watchdogs, timers, RNG and hardware cryptography via standard mechanisms. Do not activate unused SPI3, I²C1, UART1/2, ADC2, RMT, TWAI, MCPWM, PCNT, Camera Interface or internal capacitive touch without need.

GPIO45/46/42/41 are occupied by LCD QSPI. Preliminary reserve candidates: GPIO1/3/12/13; GPIO3 is a strapping pin, GPIO43/44 are UART0. Physical accessibility of GPIO and EXIO6–8 remains unverified. An unused signal does not imply an accessible contact.

## 4. Test results

Numerical data and log excerpts: [MCU Baseline](../registers/MCU_Baseline.md). Initial startup succeeded. Results apply to the minimal MCU Probe V1.0 firmware.

| ID | Test | Status |
|---|---|---|
| MCU-T01 | SoC/revision identification | PASS within Chip Info scope |
| MCU-T02 | Flash size | PASS |
| MCU-T03 | PSRAM, boot test and sample test | PASS within stated scope |
| MCU-T04 | Initial heap | PASS |
| MCU-T05 | Both cores | PASS within test task scope |
| MCU-T06 | Temperature sensor | Functional startup PASS; accuracy and range NOT TESTED |
| MCU-T07 | DFS | NOT TESTED |
| MCU-T08 | Whole-board power consumption | NOT TESTED |
| MCU-T09 | Light Sleep / Deep Sleep | NOT TESTED |
| MCU-T10 | ULP | NOT TESTED |
| MCU-T11 | Watchdog and Reset Reason | Configuration/status/reset reason read confirmed; fault injection NOT TESTED |
| MCU-T12 | Physical GPIO accessibility | NOT TESTED |

Combine remaining tests with platform hardware qualification. Do not reflash individually for every metric without need. The minimal baseline does not guarantee post-driver-init resource budgets. Temporary probe firmware is not part of the main repository.

## 5. Sources

- [ESP32-S3 Datasheet](https://documentation.espressif.com/esp32_s3_datasheet_en.pdf)
- [Waveshare schematic (official repository)](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.46/blob/119d787ed8361a0d4764fce58e34b74e658adc66/hardware/schematic/ESP32-S3-Touch-LCD-1.46-Schematic.pdf)
- [Legacy source snapshot](https://github.com/AnyDr/Remote/tree/9918c67838fc9df9f7fcf46844772d885f0863b2)
- [ESP-IDF v5.5.1 Sleep Modes](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/sleep_modes.html)
- [ESP-IDF v5.5.1 ULP RISC-V](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/ulp-risc-v.html)
- [ESP-IDF v5.5.1 Power Management](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/power_management.html)
