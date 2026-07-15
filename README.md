# Matrix Clock 3D Model

SolidWorks source files and 3D-printable models for the enclosure of Matrix Clock — a DIY LED matrix clock built on ESP32 with RTC and BLE, displaying time in a "Tetris" falling-blocks style.

Part of the Matrix Clock project:
- Firmware: [Matrix_Clock_ESP32](https://github.com/golyakoff/Matrix_Clock_ESP32)
- Android app: [Matrix_Clock_Android](https://github.com/golyakoff/Matrix_Clock_Android)

Читать по-русски: [README.ru.md](README.ru.md)

## Preview

<p align="center">
  <img src="Front.png" alt="Front view" width="45%">
  <img src="Rear.png" alt="Rear view (back cover removed)" width="45%">
</p>

## Repository layout

- `Solidworks_Sources/` — SolidWorks source files: enclosure parts (`Case-Front`, `Case-Middle`, `Case-Back`), assemblies (`Case.SLDASM`, `LedMatrixClock-Uni-Assembly.SLDASM`), and 3D models of the PCB and its components (ESP32, RTC, connectors, etc.) used to check the fit between the board and the enclosure.
- `LedMatrixClock-Uni-Assembly.STEP` — merged single-part representation of the full assembly.
- `To_Print_Big/` — STL files for the "big" enclosure variant.
- `To_Print_Small/` — STL files for the "small" enclosure variant.
- `Front.png`, `Rear.png` — assembly renders.

## Requirements

SolidWorks is required to view or edit the source files. For 3D printing, the STL files in `To_Print_*` are enough on their own.
