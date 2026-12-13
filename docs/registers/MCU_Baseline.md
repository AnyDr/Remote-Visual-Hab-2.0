# MCU Baseline — RVH 2.0

## Evidence and scope

- Test: RVH MCU Probe V1.0, single boot report on the physical controller.
- Date: 2026-12-13 (operator-provided serial log; build timestamp 01:42:08, bootloader 01:42:33).
- ESP-IDF v5.5.1; project rvh_mcu_probe; application version 1; ELF SHA256 prefix 91edbb308.
- Source: operator-supplied COM5 monitor output (115200 baud). Build, flash and application startup succeeded; exact full ELF hash and binary were not supplied.
- Minimal firmware without application peripheral drivers; results are not release resource budgets or long-term qualification.
- Evidence below is an excerpt of the supplied boot log and the full substantive probe report. No additional measurements were performed.

## Boot evidence

```text
rst:0x15 (USB_UART_CHIP_RESET),boot:0x2a (SPI_FAST_FLASH_BOOT)
I (24) boot: ESP-IDF v5.5.1 2nd stage bootloader
I (25) boot: Multicore bootloader
I (25) boot: chip revision: v0.2
I (25) boot: efuse block revision: v1.3
I (25) boot.esp32s3: Boot SPI Speed : 80MHz
I (25) boot.esp32s3: SPI Mode       : DIO
I (26) boot.esp32s3: SPI Flash Size : 16MB
I (27) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (27) boot:  1 factory          factory app      00 00 00010000 00300000
I (27) boot:  2 flash_test       Unknown data     01 81 00310000 00084000
I (28) boot:  3 model            Unknown data     01 82 00394000 005c3000
I (78) boot: Loaded app from partition at offset 0x10000
I (79) octal_psram: vendor id    : 0x0d (AP)
I (79) octal_psram: dev id       : 0x02 (generation 3)
I (80) octal_psram: density      : 0x03 (64 Mbit)
I (80) octal_psram: good-die     : 0x01 (Pass)
I (80) octal_psram: Latency      : 0x01 (Fixed)
I (80) octal_psram: VCC          : 0x01 (3V)
I (81) octal_psram: SRF          : 0x01 (Fast Refresh)
I (81) octal_psram: BurstType    : 0x01 (Hybrid Wrap)
I (81) octal_psram: BurstLen     : 0x01 (32 Byte)
I (81) octal_psram: Readlatency  : 0x02 (10 cycles@Fixed)
I (81) octal_psram: DriveStrength: 0x00 (1/1)
I (82) MSPI Timing: PSRAM timing tuning index: 5
I (82) esp_psram: Found 8MB PSRAM device
I (83) esp_psram: Speed: 80MHz
I (83) cpu_start: Multicore app
I (516) esp_psram: SPI SRAM memory test OK
I (525) cpu_start: cpu freq: 240000000 Hz
I (525) app_init: Project name:     rvh_mcu_probe
I (525) app_init: App version:      1
I (525) app_init: Compile time:     Dec 13 2026 01:42:08
I (525) app_init: ELF file SHA256:  91edbb308...
I (525) app_init: ESP-IDF:          v5.5.1
I (526) heap_init: At 3FC97338 len 000523D8 (328 KiB): RAM
I (526) heap_init: At 3FCE9710 len 00005724 (21 KiB): RAM
I (527) heap_init: At 3FCF0000 len 00008000 (32 KiB): DRAM
I (527) heap_init: At 600FE000 len 00001FE8 (7 KiB): RTCRAM
I (527) esp_psram: Adding pool of 8192K of PSRAM memory to heap allocator
I (528) spi_flash: detected chip: winbond
I (528) spi_flash: flash io: dio
I (529) main_task: Started on CPU0
I (539) main_task: Calling app_main()
```

## Probe evidence

```text
========== RVH MCU PROBE V1.0 BEGIN ==========
IDF=v5.5.1 target=esp32s3 chip_model=9 revision=2 cores=2 features=0x00000012
CPU_CONFIG_MHz=240 RTOS_CORES=2 TICK_Hz=100 RESET_REASON_CODE=11
FLASH_JEDEC_ID=0xef4018
FLASH_PHYSICAL_BYTES=16777216
FLASH_IMAGE_HEADER_BYTES=16777216
PSRAM_INITIALIZED=YES
PSRAM_DETECTED_BYTES=8388608
PSRAM_BOOT_MEMTEST=CONFIGURED (see boot log for actual result)
--- INITIAL HEAP (minimal firmware, no application drivers) ---
INTERNAL_8BIT: total=400100 free=383064 minimum_free=383064 largest=319488 bytes
INTERNAL_DMA: total=391932 free=375276 minimum_free=375276 largest=319488 bytes
PSRAM_8BIT: total=8388608 free=8386192 minimum_free=8386192 largest=8257536 bytes
NOTE: capability pools overlap; do not sum them.
--- CORES ---
CORE_0: PASS actual=0 elapsed=10000 us cycles=2400170 approx_clock=240.02 MHz
CORE_1: PASS actual=1 elapsed=10000 us cycles=2399871 approx_clock=239.99 MHz
--- PSRAM ---
PSRAM_SAMPLE_TEST: PASS bytes=262144 patterns=2 mismatches=0
NOTE: sampled allocated region only, not a full PSRAM qualification.
--- TEMPERATURE ---
I (2699) temperature_sensor: Range [-10°C ~ 80°C], error < 1°C
DIE_TEMP_1: 41.30 C
DIE_TEMP_2: 41.30 C
DIE_TEMP_3: 41.30 C
DIE_TEMP_4: 41.30 C
DIE_TEMP_5: 41.30 C
DIE_TEMP_DISABLE: ESP_OK
DIE_TEMP_UNINSTALL: ESP_OK
NOTE: die temperature, not ambient or battery; accuracy not calibrated here.
--- WATCHDOG STATUS ---
IWDT_CONFIGURED=YES timeout=300 ms
TWDT_CONFIGURED=YES timeout=5 s
TWDT_IDLE_0=ESP_OK
TWDT_IDLE_1=ESP_OK
--- FINAL HEAP ---
INTERNAL_8BIT: total=400100 free=382704 minimum_free=375840 largest=319488 bytes
INTERNAL_DMA: total=391932 free=374916 minimum_free=368052 largest=319488 bytes
PSRAM_8BIT: total=8388608 free=8386192 minimum_free=8124044 largest=8257536 bytes
NOTE: capability pools overlap; do not sum them.
NOT TESTED: DFS sweep, current/energy, sleep/wakeup, ULP, physical GPIO availability, watchdog fault injection, temperature accuracy.
========== RVH MCU PROBE V1.0 END ==========

I (3199) main_task: Returned from app_main()
```

## Interpretation

Physical Flash size: 16 MiB. PSRAM size: 8 MiB. Flash JEDEC ID identifies Winbond manufacturer and capacity; exact part suffix is not established by this ID alone. Both cores ran their assigned test tasks; approximate frequencies are not calibrated clock measurements. PSRAM boot memory test and 256 KiB two-pattern sample passed. Initial internal 8-bit free heap: 383064 B; internal DMA free heap: 375276 B; PSRAM free heap: 8386192 B. Pools overlap. Final internal free heap decreased by 360 B; PSRAM free bytes and largest block remained unchanged. PSRAM minimum free was 8124044 B during the test, consistent with temporary allocation. One run cannot establish absence or presence of a long-term leak or fragmentation. Die temperature functionality confirmed at one observed temperature; accuracy and full range not qualified. Watchdog configuration and idle task subscription status confirmed; no fault injection. No sleep, power, GPIO or ULP qualification.
