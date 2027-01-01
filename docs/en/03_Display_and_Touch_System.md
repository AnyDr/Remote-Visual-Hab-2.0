# 03 — Display & Touch System

[RU](../ru/03_Display_and_Touch_System.md) · [EN](../en/03_Display_and_Touch_System.md) · [Power](02_Power_Supply_and_Battery_Management.md) · [Hardware audit](../registers/Legacy_Hardware_Audit.md)

## 03.1 — Graphics Design Principles

Approved for Waveshare 1.46″, SPD2010, 412 × 412. Maximise visual quality within measured resource and energy budgets. Allow gradients, anti-aliasing, alpha blending, shadows, quality typography, backgrounds and smooth transitions.

- Create screen objects on demand. Allow two screens temporarily during a transition. Release the previous screen and stop its animations afterwards. Keep device state, telemetry and settings independent of UI objects.
- Redraw changed regions and skip unchanged widgets. Precompute static effects where practical and bound cache size. Stop rendering and animations while the display is off.
- Preliminary targets are up to 60 FPS for transitions, 30–60 FPS for active control and up to 30 FPS for dynamic indicators. Static content and clocks refresh when displayed data changes. Actual performance is unmeasured.
- Compare RGB565, higher internal precision with dithered RGB565 output and higher wire depth if supported. Compare quality, frame time, memory and energy on identical scenes. Formats and buffers remain open.
- Next is 03.2 Display Interface & DMA. Review HW-F04 before driver reuse. HW-T03/04 follow hardware planning.
