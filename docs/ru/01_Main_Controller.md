# 01 — Main Controller

**Статус:** согласованные принципы проектирования; первичная аппаратная квалификация выполнена частично. Не описание готовой прошивки.

[Функциональная концепция](../../FUNCTIONAL_CONCEPT.md) · [Измеренный baseline и доказательства](../registers/MCU_Baseline.md) · [Аудит исходных драйверов и карта ресурсов](../registers/Legacy_Hardware_Audit.md) · [English](../en/01_Main_Controller.md)

## 1. Платформа и границы

Waveshare ESP32-S3-Touch-LCD-1.46, ESP32-S3R8 по документации производителя. Фактический экземпляр подтвердил ESP32-S3 rev v0.2, два ядра, 16 MiB Flash (Winbond JEDEC 0xEF4018), 8 MiB Octal PSRAM. Точный суффикс Flash и физическая ревизия платы требуют проверки. Конфигурация пробника: CPU 240 MHz, Flash DIO 80 MHz, PSRAM 80 MHz, ESP-IDF 5.5.1, FreeRTOS tick 100 Hz. Это не утверждённые частоты/параметры Release Build.

## 2. Утверждённые решения MCU-01–MCU-10

| ID | Решение |
|---|---|
| MCU-01 | Использовать оба ядра; исходная группировка Core 0 — связь, Backend и системное управление/питание/диагностика; Core 1 — UI, LVGL, дисплей и ввод. Состав задач, affinity аудио и Storage, приоритеты определяются после анализа нагрузки |
| MCU-02 | Internal SRAM — критичные данные, стеки, IPC, DMA descriptors; PSRAM — крупные графические буферы, каталоги, временные и аудиоданные по необходимости; RTC SRAM — контекст сна; Flash/microSD согласно FC-14 |
| MCU-03 | DMA для QSPI LCD и I²S; SDMMC через штатный драйвер. Проверять ограничения DMA/PSRAM, lifetime буферов и совместную нагрузку. Не назначать каналы вручную без обоснования |
| MCU-04 | Исследовать DFS (80/160/240 MHz как кандидаты) по времени выполнения и энергии одинаковой задачи, а не только току |
| MCU-05 | Внутренний датчик температуры: исходный диапазон −10…+80 °C, температура кристалла, текущая/максимальная и тепловая диагностика; пороги и пригодность диапазона после проверки |
| MCU-06 | Исследовать ULP только при измеримой пользе; аппаратный RTC I²C не соответствует штатным GPIO10/11, программный I²C — кандидат, не утверждённая реализация. Новая политика FC-13 не требует ULP для выхода из DEEP SLEEP |
| MCU-07 | IWDT/TWDT, reset reason, stack/heap/progress monitoring и нагрузка ядер; таймауты по требованиям и измерениям, не наследовать HoneyComb автоматически |
| MCU-08 | Использовать только периферию с практическим назначением; проверять доступность и назначение всех компонентов (DR-001) |
| MCU-09 | Незадействованные GPIO сохранить в резерве; подтвердить физическую доступность, strapping и ограничения платы |
| MCU-10 | Обязательная аппаратная квалификация; различать статический аудит, Build, runtime и физические измерения |

## 3. Аппаратные ресурсы

Предварительное распределение по материалам Waveshare и старого пульта, подлежит проверке в профильных главах: SPI0/1 — память; SPI2 — LCD QSPI; I²C0 — Touch, IMU, RTC, EXIO; I²S0 — аудиовыход; I²S1 — микрофон (квалифицировать); SDMMC — microSD; LEDC — подсветка; ADC1 — напряжение батареи; USB Serial/JTAG — прошивка и диагностика; UART0 — кандидат сервисной связи; Wi-Fi — ESP-NOW; BLE реализовать/проверить, штатно выключить; внутренний temperature sensor, watchdog, timers, RNG и аппаратная криптография через штатные механизмы. Неиспользуемые SPI3, I²C1, UART1/2, ADC2, RMT, TWAI, MCPWM, PCNT, Camera Interface и внутренний capacitive touch не активировать без необходимости.

GPIO45/46/42/41 заняты LCD QSPI. Предварительные кандидаты резерва GPIO1/3/12/13; GPIO3 — strapping, GPIO43/44 — UART0. Физическая доступность GPIO и EXIO6–8 ещё не подтверждена. Не путать отсутствие потребителя с доступностью контакта.

## 4. Результаты испытаний

Источник численных данных и выдержки лога — [MCU Baseline](../registers/MCU_Baseline.md). Первичный запуск успешен. Результаты относятся к минимальной прошивке MCU Probe V1.0.

| ID | Проверка | Статус |
|---|---|---|
| MCU-T01 | Идентификация SoC/revision | PASS в объёме Chip Info |
| MCU-T02 | Размер Flash | PASS |
| MCU-T03 | PSRAM, boot test и выборочная проверка | PASS в указанном объёме |
| MCU-T04 | Начальный heap | PASS |
| MCU-T05 | Два ядра | PASS в объёме тестовых задач |
| MCU-T06 | Датчик температуры | Функциональный запуск PASS; точность и диапазон NOT TESTED |
| MCU-T07 | DFS | NOT TESTED |
| MCU-T08 | Потребление всей платы | NOT TESTED |
| MCU-T09 | Light Sleep / Deep Sleep | NOT TESTED |
| MCU-T10 | ULP | NOT TESTED |
| MCU-T11 | Watchdog и Reset Reason | Конфигурация/статус/чтение причины reset подтверждены; fault injection NOT TESTED |
| MCU-T12 | Физическая доступность GPIO | NOT TESTED |

Оставшиеся проверки объединить с аппаратной квалификацией платформы. Не выполнять отдельную перепрошивку ради каждого показателя без необходимости. Не считать минимальный baseline гарантией бюджета после инициализации драйверов. Временная тестовая программа не входит в основной репозиторий.

## 5. Источники

- [ESP32-S3 Datasheet](https://documentation.espressif.com/esp32_s3_datasheet_en.pdf)
- [Waveshare schematic (official repository)](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-1.46/blob/119d787ed8361a0d4764fce58e34b74e658adc66/hardware/schematic/ESP32-S3-Touch-LCD-1.46-Schematic.pdf)
- [Legacy source snapshot](https://github.com/AnyDr/Remote/tree/9918c67838fc9df9f7fcf46844772d885f0863b2)
- [ESP-IDF v5.5.1 Sleep Modes](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/sleep_modes.html)
- [ESP-IDF v5.5.1 ULP RISC-V](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/ulp-risc-v.html)
- [ESP-IDF v5.5.1 Power Management](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32s3/api-reference/system/power_management.html)
