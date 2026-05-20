# Sunton ESP32-8048S070 — Arduino IDE Configuration Guide

A working configuration guide for the Sunton ESP32-8048S070 using Arduino IDE with LovyanGFX and LVGL. This board is a 7-inch 800x480 capacitive touch display built around the ESP32-S3, sold cheaply with almost no usable documentation. This guide documents what actually works after extensive trial and error.

---

## Board Specifications

| Feature | Detail |
|---|---|
| MCU | ESP32-S3-WROOM-1 |
| Flash | 16MB QIO |
| PSRAM | 8MB OPI |
| Display | 7-inch 800x480 RGB TFT |
| Display Driver | EK9716 (RGB parallel, no SPI init required) |
| Touch Controller | GT911 capacitive (I2C address 0x5D) |
| Backlight | GPIO 2 (PWM via LEDC) |
| USB | CH340 UART chip |

The EK9716 is critical to know. Most tutorials assume an ST7262 or similar SPI panel and will not work. The EK9716 is driven entirely by the ESP32-S3 RGB parallel interface with no separate init commands.

---

## Pin Reference

### RGB Display Bus

| Signal | GPIO |
|---|---|
| PCLK | 42 |
| DE (Data Enable) | 41 |
| HSYNC | 39 |
| VSYNC | 40 |
| R0 to R4 | 14, 21, 47, 48, 45 |
| G0 to G5 | 9, 46, 3, 8, 16, 1 |
| B0 to B4 | 15, 7, 6, 5, 4 |

### Touch Controller (GT911)

| Signal | GPIO |
|---|---|
| SDA | 19 |
| SCL | 20 |
| RST | 38 |
| INT | Not connected |
| I2C Address | 0x5D |

Note that several guides and the LovyanGFX default config use I2C address 0x14. The confirmed working address on this board is 0x5D.

### Other

| Function | GPIO |
|---|---|
| Backlight | 2 |
| SD Card CS | 10 |
| SD MOSI | 11 |
| SD SCLK | 12 |
| SD MISO | 13 |

---

## Arduino IDE Setup

### Required Tools Menu Settings

| Setting | Value |
|---|---|
| Board | ESP32S3 Dev Module |
| USB CDC On Boot | Disabled |
| CPU Frequency | 240MHz (WiFi) |
| Flash Mode | DIO 80MHz |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |
| Upload Mode | UART0/Hardware CDC |
| Upload Speed | 921600 |
| USB Mode | Hardware CDC and JTAG |
| Arduino Runs On | Core 1 |

### Critical: ESP32 Arduino Core Version

The ESP32 Arduino core version matters. Versions 3.x have a bug where LCD_CAM interrupt allocation fails and the board boot loops with the error:

```
E (14) intr_alloc: No free interrupt inputs for LCD_CAM interrupt (flags 0x80E)
```

Downgrade to **2.0.17** via Boards Manager. In Arduino IDE go to **Tools > Board > Boards Manager**, search `esp32`, and select version 2.0.17.

### Critical: Flash Size Bug in Core 3.x

If for any reason you must use core 3.x, be aware that `esp32.build.flash_size` is hardcoded to 4MB in both `boards.txt` and `platform.txt` regardless of the Tools menu setting. This produces a partition table that exceeds the supposed flash size and the board boot loops with:

```
E (29) flash_parts: partition 3 invalid - offset 0x310000 size 0x300000 exceeds flash chip size 0x400000
```

The fix is to patch both files to set the default to 16MB, clear the Arduino cache, and recompile:

```bash
sed -i '' 's/^esp32s3.build.flash_size=4MB/esp32s3.build.flash_size=16MB/' \
  ~/Library/Arduino15/packages/esp32/hardware/esp32/3.3.8/boards.txt

sed -i '' 's/^build.flash_size=4MB/build.flash_size=16MB/' \
  ~/Library/Arduino15/packages/esp32/hardware/esp32/3.3.8/platform.txt

rm -rf ~/Library/Caches/arduino/sketches/
```

Using core 2.0.17 avoids this entirely.

### CH340 Driver

The board uses a CH340 USB-to-serial chip. If your Mac does not show a `/dev/cu.wchusbserial*` device when the board is plugged in, install the driver from:

```
https://www.wch-ic.com/downloads/CH341SER_MAC_ZIP.html
```

The filename says CH341 but it covers the CH340.

---

## Required Libraries

Install via Arduino IDE Library Manager.

| Library | Version |
|---|---|
| LovyanGFX | 1.2.21 or later |
| lvgl | 8.4.0 (not v9) |

LVGL v9 has a completely different driver API. The code in this guide is written for v8. If you have v9 installed, downgrade it.

---

## lv_conf.h Setup

After installing LVGL, copy the template config and place it where LVGL expects:

```bash
cp ~/Documents/Arduino/libraries/lvgl/lv_conf_template.h ~/Documents/Arduino/libraries/lv_conf.h
```

Then enable the config and the required fonts:

```bash
sed -i '' 's/#if 0/#if 1/' ~/Documents/Arduino/libraries/lv_conf.h
sed -i '' 's/#define LV_FONT_MONTSERRAT_16 0/#define LV_FONT_MONTSERRAT_16 1/' ~/Documents/Arduino/libraries/lv_conf.h
sed -i '' 's/#define LV_FONT_MONTSERRAT_24 0/#define LV_FONT_MONTSERRAT_24 1/' ~/Documents/Arduino/libraries/lv_conf.h
```

---

## Touch I2C Address Patch

LovyanGFX includes a bundled config for this board at `LGFX_Sunton_ESP32-8048S070.h`, but the I2C address is wrong. Patch it:

```bash
sed -i '' 's/cfg.i2c_addr   = 0x14;/cfg.i2c_addr   = 0x5D;/' \
  ~/Documents/Arduino/libraries/LovyanGFX/src/lgfx_user/LGFX_Sunton_ESP32-8048S070.h
```

---

## Working Sketch

Create two files in your sketch folder.

### lgfx_config.h

```cpp
#pragma once
#define LGFX_USE_V1
#include <LovyanGFX.hpp>
#include <lgfx/v1/platforms/esp32s3/Panel_RGB.hpp>
#include <lgfx/v1/platforms/esp32s3/Bus_RGB.hpp>
#include <lgfx_user/LGFX_Sunton_ESP32-8048S070.h>
```

### Main sketch (.ino)

```cpp
#include "lgfx_config.h"
#include <lvgl.h>

static LGFX lcd;
static lv_disp_draw_buf_t draw_buf;
static lv_color_t buf1[800 * 10];

static lv_obj_t *touch_label;
static lv_obj_t *coord_label;

void my_disp_flush(lv_disp_drv_t *disp, const lv_area_t *area, lv_color_t *color_p) {
  uint16_t w = area->x2 - area->x1 + 1;
  uint16_t h = area->y2 - area->y1 + 1;
  lcd.startWrite();
  lcd.setAddrWindow(area->x1, area->y1, w, h);
  lcd.writePixels((lgfx::rgb565_t *)&color_p->full, w * h);
  lcd.endWrite();
  lv_disp_flush_ready(disp);
}

void my_touchpad_read(lv_indev_drv_t *indev, lv_indev_data_t *data) {
  uint16_t x, y;
  if (lcd.getTouch(&x, &y)) {
    data->state = LV_INDEV_STATE_PR;
    data->point.x = x;
    data->point.y = y;
    char buf[32];
    snprintf(buf, sizeof(buf), "X: %d  Y: %d", x, y);
    lv_label_set_text(coord_label, buf);
  } else {
    data->state = LV_INDEV_STATE_REL;
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000);

  pinMode(2, OUTPUT);
  digitalWrite(2, HIGH);

  // GT911 reset sequence
  pinMode(38, OUTPUT);
  digitalWrite(38, LOW);
  delay(10);
  digitalWrite(38, HIGH);
  delay(100);

  lcd.init();
  lcd.setRotation(0);

  lv_init();
  lv_disp_draw_buf_init(&draw_buf, buf1, NULL, 800 * 10);

  static lv_disp_drv_t disp_drv;
  lv_disp_drv_init(&disp_drv);
  disp_drv.hor_res = 800;
  disp_drv.ver_res = 480;
  disp_drv.flush_cb = my_disp_flush;
  disp_drv.draw_buf = &draw_buf;
  lv_disp_drv_register(&disp_drv);

  static lv_indev_drv_t indev_drv;
  lv_indev_drv_init(&indev_drv);
  indev_drv.type = LV_INDEV_TYPE_POINTER;
  indev_drv.read_cb = my_touchpad_read;
  lv_indev_drv_register(&indev_drv);

  touch_label = lv_label_create(lv_scr_act());
  lv_label_set_text(touch_label, "Touch Anywhere");
  lv_obj_set_style_text_font(touch_label, &lv_font_montserrat_24, 0);
  lv_obj_align(touch_label, LV_ALIGN_CENTER, 0, 0);

  coord_label = lv_label_create(lv_scr_act());
  lv_label_set_text(coord_label, "X: -  Y: -");
  lv_obj_set_style_text_font(coord_label, &lv_font_montserrat_16, 0);
  lv_obj_align(coord_label, LV_ALIGN_BOTTOM_RIGHT, -20, -20);
}

void loop() {
  lv_timer_handler();
  delay(5);
}
```

---

## Known Issues

### Screen Tearing on Touch

When using LVGL with the GT911 on this RGB panel, reading touch coordinates via I2C during the LVGL render cycle causes visible tearing on the display. This is because RGB panels need continuous refresh and any bus interruption produces artifacts.

Workarounds include using a sprite buffer in PSRAM for double buffering, or reading touch coordinates only between LVGL frames. This is a known limitation of the LovyanGFX RGB panel implementation and not unique to this board.

### Blue Cast on Display

The EK9716 panel has a slight blue cast and washed out highlights. This is a hardware characteristic of the panel and cannot be corrected easily in software. It is visible on photos and gradients but not on solid colours or UI elements. For a dashboard or control panel application this is not a problem.

### Arduino IDE 2.x Serial Monitor

Arduino IDE 2.x sometimes does not reattach Serial Monitor after upload, showing only the bootloader output and missing all your `Serial.print` calls. Close and reopen Serial Monitor from the Tools menu, or unplug and replug the USB cable.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Boot loop with partition error | Flash size wrong in bootloader | Downgrade to core 2.0.17 or patch core 3.x files |
| White screen on boot | Normal panel default state | Wait for code to initialise display |
| Black screen, backlight on | Wrong pin order or timings | Use exact pin config in this guide |
| Garbled image like a broken TV | Wrong PCLK frequency or polarity | Use config from LovyanGFX Sunton header |
| LCD_CAM interrupt error | Core 3.x bug | Downgrade to core 2.0.17 |
| Touch not detected | Wrong I2C address | Patch LovyanGFX header to 0x5D |
| Display works but touch silent | LVGL not polling input device | Verify indev_drv registration |
| Serial Monitor silent after upload | Arduino IDE 2.x serial reattach bug | Close and reopen Serial Monitor |
| Code crashes on boot | LVGL v9 installed instead of v8 | Downgrade LVGL to 8.4.0 |
| PSRAM allocation fails | PSRAM not enabled | Set PSRAM to OPI PSRAM in Tools menu |

---

## References

- Tasmota issue thread that identified the EK9716 driver and correct pin order: https://github.com/arendst/Tasmota/issues/20341
- LovyanGFX library: https://github.com/lovyan03/LovyanGFX
- LVGL documentation: https://docs.lvgl.io

---

## Contributing

Pull requests welcome. If you find a working configuration for the screen tearing issue or gamma correction for the EK9716, please share.

---

## License

MIT.
