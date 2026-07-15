# Matrix Clock 3D Model

Исходные файлы SolidWorks и модели для 3D-печати корпуса Matrix Clock — самодельных LED-матричных часов на ESP32 с RTC и BLE, отображающих время в стиле падающих блоков "тетрис".

Часть экосистемы проекта Matrix Clock:
- Прошивка: [Matrix_Clock_ESP32](https://github.com/golyakoff/Matrix_Clock_ESP32)
- Android-приложение: [Matrix_Clock_Android](https://github.com/golyakoff/Matrix_Clock_Android)

Read in English: [README.md](README.md)

## Внешний вид

<p align="center">
  <img src="Front.png" alt="Вид спереди" width="45%">
  <img src="Rear.png" alt="Вид сзади (со снятой задней крышкой)" width="45%">
</p>

## Структура репозитория

- `Solidworks_Sources/` — исходные SolidWorks-файлы: детали корпуса (`Case-Front`, `Case-Middle`, `Case-Back`), сборки (`Case.SLDASM`, `LedMatrixClock-Uni-Assembly.SLDASM`), а также 3D-модели платы и её компонентов (ESP32, RTC, разъёмы и т.д.), использованные для проверки посадки платы в корпусе.
- `LedMatrixClock-Uni-Assembly.STEP` — объединённая в одну деталь полная сборка.
- `To_Print_Big/` — STL-файлы для печати "большого" варианта корпуса.
- `To_Print_Small/` — STL-файлы для печати "малого" варианта корпуса.
- `Front.png`, `Rear.png` — рендеры сборки.

## Требования

Для просмотра и редактирования исходников нужен SolidWorks. Для 3D-печати достаточно STL-файлов из папок `To_Print_*`.
