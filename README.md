# Sunton ESP32-8048S070 — The Practical Guide

A working configuration guide for the Sunton ESP32-8048S070, a 7-inch 800x480 capacitive touch display board built around the ESP32-S3. This board ships with almost no usable documentation and the toolchain fights you at every turn. This guide is the result of working through every problem so you don't have to.

Two paths are documented: ESPHome (recommended for fastest results) and Arduino IDE with LovyanGFX (for standalone projects without Home Assistant).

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

The EK9716 is critical to know. Most ESPHome and Arduino tutorials assume an ST7262 or similar SPI panel and will not work. The EK9716 is driven entirely by the ESP32-S3 RGB parallel interface with no separate init commands.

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

Note that several guides and the LovyanGFX default config use I2C address 0x14. Confirmed working address on this board is 0x5D.

### Other

| Function | GPIO |
|---|---|
| Backlight | 2 |
| SD Card CS | 10 |
| SD MOSI | 11 |
| SD SCLK | 12 |
| SD MISO | 13 |

---

## Path 1: ESPHome (Recommended)

ESPHome handles flash size, bootloader and partition table correctly out of the box. This is the fastest path to a working display.

### Prerequisites

- Home Assistant running somewhere on your network with the ESPHome add-on installed
- Board connected via USB

### Notes Before You Start

If Home Assistant runs in VirtualBox with a bridged adapter, OTA uploads may fail on port 3232 with "No route to host". Workaround documented below.

The `mipi_rgb` platform is the new standard but does not yet have an EK9716 model definition. Use the deprecated but working `rpi_dpi_rgb` platform.

### Working Configuration

```yaml
esphome:
  name: your-device-name
  friendly_name: Your Device

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf

logger:
  hardware_uart: UART0

api:
  encryption:
    key: "YOUR_API_KEY_HERE"

ota:
  - platform: esphome
    password: "YOUR_OTA_PASSWORD"

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  manual_ip:
    static_ip: 192.168.x.xxx
    gateway: 192.168.x.1
    subnet: 255.255.255.0
  ap:
    ssid: "Fallback Hotspot"
    password: "fallback_password"

captive_portal:

psram:
  mode: octal
  speed: 80MHz

i2c:
  - id: touch_i2c
    sda: 19
    scl: 20
    frequency: 400kHz

touchscreen:
  - platform: gt911
    id: my_touch
    display: my_display
    address: 0x5D
    reset_pin: 38
    i2c_id: touch_i2c

display:
  - platform: rpi_dpi_rgb
    id: my_display
    auto_clear_enabled: false
    pclk_frequency: 16MHz
    pclk_pin: 42
    de_pin: 41
    hsync_pin: 39
    vsync_pin: 40
    dimensions:
      width: 800
      height: 480
    hsync_back_porch: 16
    hsync_front_porch: 210
    hsync_pulse_width: 30
    vsync_back_porch: 10
    vsync_front_porch: 22
    vsync_pulse_width: 13
    pclk_inverted: true
    data_pins:
      red:
        - 14
        - 21
        - 47
        - 48
        - 45
      green:
        - 9
        - 46
        - 3
        - 8
        - 16
        - 1
      blue:
        - 15
        - 7
        - 6
        - 5
        - 4

lvgl:
  displays:
    - my_display
  touchscreens:
    - my_touch
  pages:
    - id: main_page
      bg_color: 0x1C1C1C
      widgets:
        - label:
            text: "Hello World"
            align: CENTER
            text_color: 0xFFFFFF

light:
  - platform: monochromatic
    output: backlight_output
    name: "Backlight"
    id: backlight
    default_transition_length: 0s
    restore_mode: ALWAYS_ON

output:
  - platform: ledc
    pin: 2
    id: backlight_output
    channel: 0
    max_power: 0.7
```

### First Time Install

The first compile takes 5 to 10 minutes as ESP-IDF downloads toolchains. Subsequent compiles are much faster.

If OTA fails with "No route to host" from a VirtualBox HA instance, use manual download instead. Click **Install > Manual download** in the ESPHome dashboard, then flash the resulting binary with esptool:

```bash
esptool --chip esp32s3 --port /dev/cu.wchusbserial1420 --baud 921600 \
  --before default-reset --after hard-reset \
  write-flash 0x0 your-device-name.factory.bin
```

If the port is locked, kill the holding process first:

```bash
kill $(lsof -t /dev/cu.wchusbserial1420)
```

### Display Quirks

The EK9716 panel has a slight blue cast and washed out highlights. This is a hardware characteristic and cannot be corrected via ESPHome since `rpi_dpi_rgb` does not support gamma tables. The cast is visible on photos and gradients but not on solid colours or UI elements.

The backlight is bright. Setting `max_power: 0.7` on the LEDC output reduces it to a more comfortable level without sacrificing visibility.

---

## Path 2: Arduino IDE with LovyanGFX

This path is harder but produces a standalone device with no HA dependency. Reserve a couple of hours for the toolchain fights.

### Required Settings (Tools Menu)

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

The ESP32 Arduino core version matters. Versions 3.x have a bug where `LCD_CAM interrupt allocation` fails and the board boot loops with the error `No free interrupt inputs for LCD_CAM interrupt`. Downgrade to **2.0.17** via Boards Manager.

### Critical: Flash Size Bug in Core 3.x

If you must use core 3.x, be aware that `esp32.build.flash_size` is hardcoded to 4MB in `boards.txt` regardless of the Tools menu setting. This produces a partition table that exceeds the supposed flash size and the board boot loops. Patch `boards.txt` and `platform.txt` to set the default to 16MB, clear the Arduino cache, and recompile.

### Required Libraries

| Library | Version |
|---|---|
| LovyanGFX | 1.2.21 |
| lvgl | 8.4.0 |

LVGL v9 has a completely different driver API. The code below is for v8.

### lv_conf.h Setup

After installing LVGL, copy the template config:

```bash
cp ~/Documents/Arduino/libraries/lvgl/lv_conf_template.h ~/Documents/Arduino/libraries/lv_conf.h
```

Then enable it and the required fonts:

```bash
sed -i '' 's/#if 0/#if 1/' ~/Documents/Arduino/libraries/lv_conf.h
sed -i '' 's/#define LV_FONT_MONTSERRAT_16 0/#define LV_FONT_MONTSERRAT_16 1/' ~/Documents/Arduino/libraries/lv_conf.h
sed -i '' 's/#define LV_FONT_MONTSERRAT_24 0/#define LV_FONT_MONTSERRAT_24 1/' ~/Documents/Arduino/libraries/lv_conf.h
```

### Touch I2C Address Patch

LovyanGFX's bundled Sunton header has the wrong I2C address. Edit it:

```bash
sed -i '' 's/cfg.i2c_addr   = 0x14;/cfg.i2c_addr   = 0x5D;/' \
  ~/Documents/Arduino/libraries/LovyanGFX/src/lgfx_user/LGFX_Sunton_ESP32-8048S070.h
```

### Working Sketch

Create two files in your sketch folder.

**lgfx_config.h:**

```cpp
#pragma once
#define LGFX_USE_V1
#include <LovyanGFX.hpp>
#include <lgfx/v1/platforms/esp32s3/Panel_RGB.hpp>
#include <lgfx/v1/platforms/esp32s3/Bus_RGB.hpp>
#include <lgfx_user/LGFX_Sunton_ESP32-8048S070.h>
```

**Main sketch (.ino):**

```cpp
#include "lgfx_config.h"
#include <lvgl.h>

static LGFX lcd;
static lv_disp_draw_buf_t draw_buf;
static lv_color_t buf1[800 * 10];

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
  } else {
    data->state = LV_INDEV_STATE_REL;
  }
}

void setup() {
  Serial.begin(115200);
  delay(2000);

  pinMode(2, OUTPUT);
  digitalWrite(2, HIGH);

  pinMode(38, OUTPUT);
  digitalWrite(38, LOW);
  delay(10);
  digitalWrite(38, HIGH);
  delay(100);

  lcd.init();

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

  lv_obj_t *label = lv_label_create(lv_scr_act());
  lv_label_set_text(label, "Touch Anywhere");
  lv_obj_align(label, LV_ALIGN_CENTER, 0, 0);
}

void loop() {
  lv_timer_handler();
  delay(5);
}
```

### Known Issue: Screen Tearing on Touch

When using LVGL with the GT911 on this RGB panel, reading touch coordinates via I2C during the LVGL render cycle causes visible tearing on the display. This is because RGB panels need continuous refresh and any bus interruption produces artifacts. Workarounds include using a sprite buffer in PSRAM for double buffering, or reading touch coordinates only between LVGL frames. This is a known limitation of the LovyanGFX RGB panel implementation.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Boot loop with partition error | Wrong flash size in bootloader | Use ESPHome, or downgrade to core 2.0.17 |
| White screen on boot | Normal panel default state | Wait for code to initialise display |
| Black screen, backlight on | Wrong pin order or timings | Use the exact pin config in this guide |
| Garbled image | Wrong PCLK frequency or polarity | Set 16MHz and pclk_inverted true |
| LCD_CAM interrupt error | Core 3.x bug | Downgrade to core 2.0.17 |
| Touch not detected | Wrong I2C address | Use 0x5D, not 0x14 |
| Display works but touch silent | LVGL not polling input device | Verify indev_drv registration |
| OTA fails from VirtualBox | Bridged network port blocking | Use manual download and esptool |
| Serial Monitor silent after upload | Arduino IDE 2.x serial reattach bug | Close and reopen Serial Monitor |
| Blue cast on photos | Panel gamma characteristic | Hardware limitation, not fixable in software |

---

## References

- Tasmota issue thread that identified the EK9716 driver and correct pin order: https://github.com/arendst/Tasmota/issues/20341
- LovyanGFX library: https://github.com/lovyan03/LovyanGFX
- ESPHome documentation: https://esphome.io
- Original manufacturer documentation: http://pan.jczn1688.com/directlink/1/ESP32%20module/7.0inch_ESP32-8048S070.zip

---

## Contributing

Pull requests welcome. If you find a working configuration for the screen tearing issue in Arduino, or successful gamma correction for the EK9716, please share.

---

## License

MIT. Use this however helps you.
