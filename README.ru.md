# Matrix Clock 3D Model

Исходные файлы SolidWorks и модели для 3D-печати корпуса Matrix Clock — самодельных LED-матричных часов на ESP32 с RTC и BLE, отображающих время в стиле падающих блоков "тетрис".

Часть экосистемы проекта Matrix Clock:
- Прошивка: [Matrix_Clock_ESP32](https://github.com/golyakoff/Matrix_Clock_ESP32)
- Android-приложение: [Matrix_Clock_Android](https://github.com/golyakoff/Matrix_Clock_Android)
- Плата (PCB): [Matrix_Clock_PCB](https://github.com/golyakoff/Matrix_Clock_PCB)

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

## Дополнительные компоненты, необходимые для сборки

Печатная плата с модулем ESP32:
- [Matrix_Clock_PCB](https://github.com/golyakoff/Matrix_Clock_PCB)

RGB LED-модуль 64 x 32 пикселя, варианты:
- Поменьше: модуль P2.5, размер 160 x 80 мм
- Побольше: модуль P3.0, размер 192 x 96 мм

Рассыпуха:
- Металлический разъём питания DC-099 2.1мм x 5.5мм
- Латунный винт с потайной головкой с накаткой, M5 × 12 мм (головка Ø12)
- Шайба M5: 2 шт.
- Гайка M5: 1 шт.
- Винты M3 x 25: 4 шт.
- Винты M3 x 16: 4 шт.
- Винты M3 x 10: 4 шт.
- Плоская шайба M3: 8 шт.
- Латунные термовставки (Heat-Set Inserts): 4 шт.
- ? Фоторезистор LDR (пока не используется прошивкой)

Кабели:
- Шлейф IDC, шаг 2.54мм, 16 контактов (2×8), 10 см: 2 шт. (обычно идёт в комплекте с LED-модулем)
- Кабель питания с разъёмом JST-B2P-VH 3.96мм: 1 шт. (обычно идёт в комплекте с LED-модулем)

Блок питания:
- Постоянного тока 5 Вольт 2 Ампера