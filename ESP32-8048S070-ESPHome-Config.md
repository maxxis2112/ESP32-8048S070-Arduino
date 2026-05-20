# Sunton ESP32-8048S070 — ESPHome Configuration Guide

**Board:** Sunton ESP32-8048S070  
**Display:** 7-inch 800x480 RGB TFT (EK9716 driver)  
**MCU:** ESP32-S3 (16MB Flash, 8MB OPI PSRAM)  
**Touch:** GT911 capacitive  
**Tested with:** ESPHome 2026.4.5  

---

## Background

This board uses the EK9716 display driver connected via the ESP32-S3's native RGB parallel interface. It is **not** an SPI display and requires no separate init commands — the panel is driven entirely by the RGB bus. This distinction matters because most ESPHome display examples target SPI panels and will not work here.

The `rpi_dpi_rgb` platform (deprecated but functional in ESPHome 2026.x) is the correct driver. The replacement `mipi_rgb` platform requires a `model` field that does not yet exist for this panel and should be avoided until ESPHome adds native EK9716 support.

---

## Hardware Summary

| Feature | Detail |
|---|---|
| Resolution | 800 x 480 |
| Display driver | EK9716 (RGB parallel, no SPI init) |
| Flash | 16MB QIO |
| PSRAM | 8MB OPI |
| Touch controller | GT911 (I2C) |
| Backlight | GPIO 2 (PWM via LEDC) |
| Touch SDA | GPIO 19 |
| Touch SCL | GPIO 20 |
| Touch RST | GPIO 38 |
| Touch INT | Not connected |
| SD Card CS | GPIO 10 |

---

## Critical Notes Before You Start

### Flash Size
The ESP32-S3 Arduino core 3.x defaults to 4MB flash regardless of the Tools menu setting. This causes a boot loop with the error `partition exceeds flash chip size`. If using Arduino IDE you must manually flash a corrected bootloader. ESPHome handles this correctly and does not have this problem.

### OTA Upload from VirtualBox
If Home Assistant runs inside VirtualBox with a bridged network adapter, OTA uploads may fail with `No route to host` on port 3232. Fix this by assigning a static IP to the board in your ESPHome config and ensuring your host machine can route to that IP. If OTA still fails, use manual download and flash via esptool.

### Framework
Use `esp-idf`. The `arduino` framework works for basic display output but LVGL integration requires `esp-idf`. All testing was done with `esp-idf`.

### Display Initialisation
The panel powers on white before ESPHome initialises the RGB interface. This is normal and confirms the display hardware is working. If you see white on boot, the hardware is fine.

---

## Pin Reference

### RGB Display Bus

| Signal | GPIO |
|---|---|
| PCLK | 42 |
| DE (Data Enable) | 41 |
| HSYNC | 39 |
| VSYNC | 40 |
| R0 | 14 |
| R1 | 21 |
| R2 | 47 |
| R3 | 48 |
| R4 | 45 |
| G0 | 9 |
| G1 | 46 |
| G2 | 3 |
| G3 | 8 |
| G4 | 16 |
| G5 | 1 |
| B0 | 15 |
| B1 | 7 |
| B2 | 6 |
| B3 | 5 |
| B4 | 4 |

### Timing Parameters

| Parameter | Value |
|---|---|
| PCLK Frequency | 16MHz |
| PCLK Inverted | true |
| HSYNC Back Porch | 16 |
| HSYNC Front Porch | 210 |
| HSYNC Pulse Width | 30 |
| VSYNC Back Porch | 10 |
| VSYNC Front Porch | 22 |
| VSYNC Pulse Width | 13 |

### Touch Controller (GT911)

| Signal | GPIO |
|---|---|
| SDA | 19 |
| SCL | 20 |
| RST | 38 |
| INT | Not connected (-1) |
| I2C Address | 0x14 (alt: 0x5D) |

---

## Working ESPHome Configuration

```yaml
esphome:
  name: your-device-name
  friendly_name: Your Device Name

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf

logger:
  hardware_uart: UART0

api:
  encryption:
    key: "YOUR_KEY_HERE"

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
    lambda: |-
      it.fill(Color(255, 0, 0));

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
```

---

## Adding LVGL

Replace the `lambda` display block with an LVGL configuration for proper UI rendering:

```yaml
lvgl:
  displays:
    - my_display
  pages:
    - id: main_page
      widgets:
        - label:
            text: "Hello World"
            align: CENTER
            text_color: 0xFFFFFF
```

Remove the `lambda` key from the display block entirely when using LVGL.

---

## Touch Configuration (GT911)

Add the following to enable touch input:

```yaml
touchscreen:
  - platform: gt911
    id: my_touch
    display: my_display
    address: 0x14
    i2c_id: touch_i2c
    reset_pin: 38

i2c:
  - id: touch_i2c
    sda: 19
    scl: 20
    frequency: 400kHz
```

If touch is not detected, try I2C address `0x5D` instead of `0x14`. The address depends on the state of the INT pin at boot.

---

## Flashing via esptool (Manual)

If OTA is unavailable, flash the factory binary directly:

```bash
esptool --chip esp32s3 --port /dev/cu.wchusbserial1420 --baud 921600 \
  --before default-reset --after hard-reset \
  write-flash 0x0 your-device-name.factory.bin
```

On macOS, kill any process holding the serial port before flashing:

```bash
kill $(lsof -t /dev/cu.wchusbserial1420)
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| White screen on boot | Normal — panel default state | Wait for ESPHome init |
| Black screen, backlight on | Wrong pin order or timing | Use exact pin config above |
| Garbled/broken TV image | Wrong PCLK frequency or polarity | Set 16MHz and pclk_inverted: true |
| Boot loop, partition error | Wrong flash size in bootloader | Use ESPHome, not Arduino IDE uploader |
| OTA fails, no route to host | VirtualBox network routing | Set static IP, use manual flash |
| Touch not detected | Wrong I2C address | Try 0x5D instead of 0x14 |

---

## References

- Tasmota issue thread that identified the EK9716 driver and correct pin order: https://github.com/arendst/Tasmota/issues/20341
- LovyanGFX official board config: `LGFX_Sunton_ESP32-8048S070.h` (included in LovyanGFX 1.2.x)
- Manufacturer documentation: http://pan.jczn1688.com/directlink/1/ESP32%20module/7.0inch_ESP32-8048S070.zip
