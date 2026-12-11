# Engineering Portfolio

A progressive set of engineering builds, ordered from a single automation script to a complete hardware product. Each level is self-contained and runnable.

## Projects

| Level | Project | What it demonstrates |
|---|---|---|
| 1 — Easy | [PDF data extraction](01-pdf-to-excel/) | Parallel Python pipeline (`pdfplumber`, PyMuPDF, Pydantic, openpyxl) turning invoice PDFs into validated Excel and JSON |
| 2 — Medium | [Parametric CAD](02-cad-3d-modeling/) | OpenSCAD chassis with real mounting geometry, exported to printable STL/GLB and rendered in Blender |
| 3 — Hard | [KiCad avionics](03-kicad-pcb-avionics/) | Four DRC-clean boards — flight computer, power distribution, motor driver, CAN radio — with 3D exports and wiring |
| 4 — Flagship | [Full robotics product](04-full-robotics-product/) | ESP32 firmware, physics simulation, telemetry dashboard, avionics and a 6-wheel rocker-bogie rover |

## Quick start

```bash
# Level 1
cd 01-pdf-to-excel
pip install pdfplumber pymupdf pydantic openpyxl
python extract.py samples/ --out output/

# Level 2 (requires OpenSCAD)
cd 02-cad-3d-modeling
openscad -o chassis.stl chassis.scad
```

Levels 3 and 4 open in KiCad 10 and the companion robotics repository respectively.

## Showcase

Open [`index.html`](index.html) for the visual walkthrough of every build.

## Repository layout

```
01-pdf-to-excel/          Extraction pipeline, samples and outputs
02-cad-3d-modeling/       OpenSCAD source, STEP/STL/GLB exports
03-kicad-pcb-avionics/    KiCad projects and 3D renders
04-full-robotics-product/ Architecture and rover model
index.html                Portfolio presentation
```
