# SakuIoT Lab

Interactive, mobile-first IoT learning lab in Bahasa Indonesia.

This product contains three deterministic browser labs:
- Kebun Pintar: soil-moisture, temperature/humidity, pump and fan logic.
- Penjaga Tandon: water level, fill-pump and overflow logic.
- Ruang Hemat Energi: presence, relative brightness, lighting and ventilation logic.

The downloadable single-file HTML is compressed as `dist/SakuIoT-Lab.html.gz`. Download it and decompress it to `SakuIoT-Lab.html`; it runs locally in a modern browser without a server or network connection.

## Commercial pack

The paid Starter Pack is distributed separately from this public repository. It includes three ESP32 PlatformIO starter projects, BOM files, pin maps, calibration notes, lesson plans, test checklists and a plain-language license. The paid ZIP must not be committed here.

## Scope and safety

The browser is a deterministic rule-engine teaching aid, not a circuit simulator or MCU emulator. Firmware is starter code and has not been physically validated by the publisher. Calibrate actual sensors, verify voltage and pinout, and use low-voltage DC loads with appropriate drivers. Never connect beginner projects to mains electricity.

## Local verification

Run `npm test`, `npm run check`, `npm run build:firmware-fixtures` and `npm run build:single`. The PlatformIO cloud workflow compiles all three generated ESP32 firmware fixtures.
