# R14 · 4× NVIDIA CMP 170HX Air Duct for 2× ARCTIC S8038-10K

**[Download R14 · ZIP](https://github.com/dimasalmin/cmp170hx-r14/raw/refs/heads/main/CMP170HX_R14_Community.zip)** · [A4 fit guide · PDF](CMP170HX_R14_Fit_Guide.pdf) · [Инструкция на русском](README_RU.md) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[Fit calculator · RU / EN](https://dimasalmin.github.io/cmp170hx-r14/) · [CMP Wiki](https://cmp.wiki/wiki/Printable_shrouds_and_ducts#R14_fit_and_installation) · [Printables](https://www.printables.com/model/1983751-r14-air-duct-for-4x-nvidia-cmp-170hx-and-2x-arctic) · [Thingiverse](https://www.thingiverse.com/thing:7461398) · [Cults3D](https://cults3d.com/ru/3d-model/gadzhet/r14-vozduhovod-dlya-4-nvidia-cmp-170hx-pod-dva-arctic-s8038-10k) · [GitHub · R14](https://github.com/dimasalmin/cmp170hx-r14/releases/tag/R14)

![Installed R14 duct with four CMP 170HX cards and two ARCTIC fans](01_Installed.jpg)

| Part | Use |
| --- | --- |
| [R14_Duct.stl](R14_Duct.stl) · [STEP](R14_Duct.step) | Print one full duct after checking the fit. |
| [R14_Fan.stl](R14_Fan.stl) | Check the fan rails and screw fit with one fan. |
| [R14_Seat.stl](R14_Seat.stl) | Check the collar on all four cards at once. |
| W39 · in the ZIP | Optional wider slot for a tight fan fit. Print its gauge first. |

The ZIP includes both slot widths, STEP files, geometry-only 3MF files, the fit guide and five photos.


I built this duct to run four passive CMP 170HX cards in a tower case. Two 80 × 80 × 38 mm fans push air through one printed chamber into all four heatsinks. The fans slide in from the side, so I can mount the empty duct first and still reach the four power plugs.

The photos show my working build with a HUANANZHI H12D-8D in a Fractal Design Define XL R2 with both HDD cages removed. I printed the part in PETG on a Creality Ender-3 V3 SE. [Operating telemetry recorded on 28 December 2026](THERMAL_2026-12-28.md) shows sampled peaks of 58 °C GPU core and 71 °C HBM during ordinary inference, with a combined sampled GPU power peak of 805 W. This is not a steady-state stress test; individual fan RPM, ambient temperature and noise have not been verified.

## Will it fit?

- Four matching, passive, dual-slot CMP 170HX cards at 40.64 mm centre spacing. All four ends must line up. The nominal stack is 160.42 × 98.50 mm. The collar fits over the last 18 mm of the cards.
- Two ARCTIC S8038-10K fans with a 71.5 mm square mounting pattern. A standard 80 × 25 mm case fan is too shallow.
- Allow 127 mm from the ends of the cards once installed, at least 142 mm to slide the empty duct on and about 165 mm to work with a 35 mm bit holder. Direct access through the front panel works too. Keep the intakes clear.
- For a different case or board, check the two full-size A4 templates in the guide. Verify the power plugs, all four M3 mounting points and nearby headers. Other GPU models and different card spacing have not been tested.

## What to print

1. Try **Fan** with one fan and its four supplied screws. Check **Seat** on all four cards together. Both pieces are gauges.
2. Print **one Duct** at 100%. Start with the 38.64 mm slot. W39 is an alternative clearance, with no separate fit confirmation. If a cleaned gauge binds only on the thickness of the fan, test **W39** (39.20 mm) before choosing the matching duct. A larger gap can leak more air.
3. Print with the collar down and screw tabs up. The reference PETG profile uses a 0.4 mm nozzle, 0.28 mm layers, 3 walls, 4 top and bottom layers, 23% grid and a 5 mm brim. Use snug supports everywhere for Fan and Duct. Seat prints without supports. The main part measures 173.37 × 104.12 × 140.88 mm. OrcaSlicer estimates 179 g and 10 h 25 min including supports.

The 3MF files contain geometry only. Set the printer and material in your slicer.

## Installation

Power off and unplug the system. Secure the cards, then slide on the empty duct. Use the existing M3 mounting points with flat washers, checking thread engagement before tightening. Add a separate support from the case floor under the lower pad. Never use the screws to pull misaligned cards together.

Slide the fans in with the airflow arrows pointing toward the heatsinks. Use the eight supplied fan screws from the front. Each screw should pass freely through the printed tab and cut its thread in the nearest fan flange. Keep the leads away from the blades and power latches.

[ARCTIC specifies at least 1.7 A per fan header](https://support.arctic.de/en/s8038-10k). Check the header rating or use a suitable separately powered controller. Monitor both fans and all four cards as you increase load. Stop the workload if either fan stalls.

Designed in FreeCAD with AI assistance. Photos show the printed part and the actual installation.

If you build one, please share your case, board, fan speed, per-card power, room temperature and temperatures of all four cards under a sustained workload. It would be useful to see how the two middle cards compare with the outer pair.


## Build photos

| Fan screw tabs | Power cutouts and mounting points |
| --- | --- |
| ![Screw tabs](02_Screw_tabs.jpg) | ![Card side](03_Card_side.jpg) |
| ![Fan rails](04_Fan_guides.jpg) | ![Collar](05_Shell.jpg) |
| Side-loading fan rails | Outside of the printed shell |

---

[Dima Salmin (@dimasalmin) · CMP 170HX R14](https://github.com/dimasalmin/cmp170hx-r14) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

