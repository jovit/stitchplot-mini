# StitchPlot Mini

A portable, **~90% 3D-printed CoreXY cross-stitch pattern plotter** that transfers large cross-stitch patterns onto **16-count Aida fabric** using **water-soluble fabric marking pens** and **backlit computer-vision alignment**.

Instead of building a giant aluminum CNC frame, StitchPlot Mini magnetically clamps onto a `104 × 104 mm` (~65 × 65 stitch) patch of arbitrarily large Aida cloth over a thin backlit tray. After dotting a section (10×10 grid + active colors + 3 edge fiducials), lift the machine, slide to the next overlapping section, and let the overhead 8 MP camera + 4.3" touchscreen / phone web app lock onto the glowing weave holes automatically.

<p align="center">
  <img src="renders/00_hero_iso.png" alt="StitchPlot Mini V10 Assembly Render" width="760" />
</p>

---

## Key Features

- **Portable Magnetic Sandwich (`104 × 104 mm` active window):** 8 pairs of `Ø10 × 3 mm` N52 magnets clamp the Aida drum-tight between the base frame and a 10 mm thin 5V COB LED backlight tray—no hoop creasing, no fabric size limit.
- **100%-Orthogonal Dual-Plane CoreXY:** Zero aluminum extrusions, zero diagonal belt crossovers, oil-free `RJ4JP-01-08` drylin bearings (no grease near white cloth), and independent front M3 screw belt tensioners (`10 mm` travel / `20 mm` belt take-up).
- **Zero-Support Bambu Lab P1S Printability:** All **25 STL parts** slice support-free across 4 standard `256 × 256 mm` plates with 45° bed/top chamfers and vertical corner fillets.
- **Compliant Flexure Z-Tapper:** Print-in-place `0.8 mm` PETG parallel-beam leaf springs + MG90S servo cam lift (`+4.8 mm` UP, ~40 g feather-light tap DOWN) with a tool-free `Ø9.6 mm` snap-in C-clip and `04D` depth collars for 2-second repeatable color swaps.
- **Tool-Free Snap-On Electronics (M3-Only Fasteners):** MKS DLC32 V2.1, IMX179 8 MP USB camera, MG90S servo, both `KW11-3Z` endstops, 4.3" DSI capacitive touchscreen, and vented controller pod lid all snap in with **zero M2 screws**.
- **Voron V0.2-Style Moving Cable Routing:** Rear-left filament-stiffened servo umbilical (`04A` → `01B` rear-left anchor tower) and outer-left horizontal X-Min U-loop stay 100% clear of the belts, fabric, and overhead camera FOV.
- **Standalone + Wi-Fi Ready:** Powered by a single **12V 5A** adapter driving the MKS DLC32 V2.1 (ESP32 FluidNC) and an onboard **Raspberry Pi 4B + 4.3" DSI touchscreen** with built-in Wi-Fi for phone/web control.

<p align="center">
  <img src="StitchPlot_Mini_Animation.gif" alt="StitchPlot Mini Kinematics Animation" width="680" />
</p>

---

## Repository Contents

| Path | Description |
|---|---|
| [`StitchPlot_Mini_Assembly_Manual.pdf`](StitchPlot_Mini_Assembly_Manual.pdf) | **28-page Voron-style landscape build manual** with 1:1 printable screw sizing gauge, 4-plate Bambu Lab P1S guide, step-by-step callout renders (`A.1`–`H.2`), orthogonal belt map, wiring diagram, and ink wash-out safety rules. |
| [`BOM_AliExpress.md`](BOM_AliExpress.md) | Complete **21-item AliExpress Bill of Materials** (~$175–$185 standalone with Pi 4B + 4.3" screen, or ~$105 tethered to a laptop) with exact options, links, and M3-only screw counts. |
| [`stl/`](stl/) | All **25 ready-to-slice, zero-support V10 STL files** exported directly from Fusion 360 (verified `0` collisions across all 10 extreme kinematic poses). |
| [`cad/`](cad/) | Full parametric CAD source: native Fusion 360 archive (`StitchPlot_Mini_CoreXY_V10.f3d`, including 12 As-Built Joints, 9 RigidGroups, and 5 MotionLinks) + universal `StitchPlot_Mini_CoreXY_V10.step`. |
| [`fluidnc_config.yaml`](fluidnc_config.yaml) | Ready-to-upload **FluidNC CoreXY** configuration for Makerbase MKS DLC32 V2.1 (`80 steps/mm`, rear camera-park homing, MG90S `rc_servo` Z-tap). |
| [`diagrams/`](diagrams/) | High-resolution technical schematics: orthogonal CoreXY belt routing, single-cord wiring pinout, Bambu Lab P1S 4-plate map, and 4.3" touchscreen alignment UI concept. |
| [`renders/`](renders/) | Isometric, top-down, and subsystem CAD renders. |

---

## Dual-Plane CoreXY Belt Routing & Wiring

<p align="center">
  <img src="diagrams/diag_corexy_belts.png" alt="Orthogonal CoreXY Belt Routing" width="49%" />
  <img src="diagrams/diag_wiring.png" alt="Single-Cord Electronics Wiring" width="49%" />
</p>

---

## Quick Start

1. **Order Parts:** Follow [`BOM_AliExpress.md`](BOM_AliExpress.md) (all 21 parts verified on AliExpress; M3 fasteners only).
2. **3D Print (Zero Supports):** Slice the 25 STLs in [`stl/`](stl/) on a Bambu Lab P1S (or any `250 × 250 mm+` printer) using `0.20 mm` layers, `3–4` walls, `20–25%` Gyroid, and **PETG** for snap-fit parts (`04B`, `04D`, `05B`, `05C`, `06A`, `06B`).
3. **Assemble & Wire:** Follow [`StitchPlot_Mini_Assembly_Manual.pdf`](StitchPlot_Mini_Assembly_Manual.pdf) page by page (`A.1` → `H.2`).
4. **Flash Firmware:** Flash **FluidNC** onto the MKS DLC32 V2.1 via [installer.fluidnc.com](https://installer.fluidnc.com) and upload [`fluidnc_config.yaml`](fluidnc_config.yaml) as `/config.yaml`.

> **Water-Soluble Ink Safety Reminder:** Always wash-test every new pen batch on scrap 16-count Aida and rinse finished work thoroughly in **cold plain water first**—never apply soap, detergent, warm water, or an iron until every trace of water-soluble ink has completely dissolved.

---

## License

Released under the [MIT License](LICENSE).
