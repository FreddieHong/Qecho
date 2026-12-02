# Third-party notices

Qecho v2.0 uses the user-supplied PNG portraits in `../Image/`. Their original
files are preserved; preparation metadata is in `assets/manifest.json`.
The kiss SVG and its CoreGraphics rasterizer were drawn for this project.

## LVGL 8.4.0

- Source: Waveshare's official `ESP32-S3-Touch-AMOLED-1.75C-main.zip`, `examples/arduino/libraries/lvgl/`.
- Upstream: https://github.com/lvgl/lvgl
- License: MIT; retained at `src/lvgl/LICENCE.txt`.
- Local configuration: `src/lv_conf.h`; vendor source is bundled under `src/lvgl/`.

## PubSubClient 2.8

- Upstream: https://github.com/knolleary/pubsubclient
- Author: Nick O'Leary.
- License: MIT; retained at `src/pubsubclient/LICENSE.txt`.

## CST9217 touch protocol

- `TestTouch.cpp` and `TestTouchState.h` use the CST9217 report format documented in lewisxhe's SensorLib and the panel orientation in Waveshare's LVGL example.
- Upstream: https://github.com/lewisxhe/SensorLib
- License notice retained at `licenses/SensorLib-MIT.txt`.

## ES8311 codec driver

- `es8311.c`, `es8311.h`, `es8311_reg.h` retain their Espressif copyright and Apache-2.0 SPDX notices.
- Apache license text: `licenses/Apache-2.0.txt`.

## Fonts

- Bundled LVGL fonts remain covered by their source-file notices.
- `TestFont.c` contains a raster subset generated on this Mac for this local prototype. Source, coverage and regeneration details: `tools/FONT.md`.

## External dependencies

Arduino-ESP32, GFX Library for Arduino and XPowersLib are installed separately through Arduino IDE. Their source and licenses are not redistributed in this sketch package.
