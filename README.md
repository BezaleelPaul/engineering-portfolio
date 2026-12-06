# Engineering & Robotics Project Showcase (Easy → Hard)

A progressive collection of verified engineering builds, ordered from foundational automation scripts to full-stack hardware and robotics systems.

## Level 1 — Easy: Automated PDF Data Extraction Pipeline (`01-pdf-to-excel/`)
- Parallel Python batch processor using `pdfplumber`, `PyMuPDF`, `Pydantic`, and `openpyxl` to extract structured fields from PDF documents into formatted Excel (`.xlsx`) and JSON.

## Level 2 — Medium: Parametric 3D Mechanical CAD (`02-cad-3d-modeling/`)
- Parametric OpenSCAD rover chassis (`chassis.scad`) with M3 mounting standoffs and ultrasonic sensor cutouts, exported as 3D-printable `.stl`/`.glb` and rendered in Blender 5.0.

## Level 3 — Hard: Multi-Board KiCad 10 Avionics & Wiring (`03-kicad-pcb-avionics/`)
- Four DRC-clean KiCad 10 boards (`flight_computer`, `pdb`, `motor_driver`, `can_radio` — `0` real violations, `0` unconnected items), exported via VRML into Blender EEVEE with 3D components and end-to-end wiring harnesses.

## Level 4 — Complex / Flagship: Full Robotics Product & Space Rover (`04-full-robotics-product/`)
- End-to-end autonomous robotics system combining ESP32 C++ kinematics & PID firmware, 2D physics simulation, live telemetry web dashboard, KiCad avionics, 6-wheel rocker-bogie Space Rover 3D model, and interactive Archify system architecture.
