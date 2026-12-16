# desktop-duck-releases
Firmware for Desktop Ducky. Ducks download updates from here by themselves.

## 2.8" Cheap Yellow Display boards (2.3.0, pre-release)

**Not yet run on real hardware.**

| Board | Full image for the first flash (at `0x0`) | Over-the-air image |
|---|---|---|
| Hosyond / LCDWiki 2.8" E32R28T (ILI9341) | [factory-e32r28t.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/factory-e32r28t.bin) | [firmware-e32r28t.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/firmware-e32r28t.bin) |
| ESP32-2432S028, one USB port (ILI9341) | [factory-cyd28-ili9341.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/factory-cyd28-ili9341.bin) | [firmware-cyd28-ili9341.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/firmware-cyd28-ili9341.bin) |
| Two USB ports (ST7789) | [factory-cyd28-st7789.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/factory-cyd28-st7789.bin) | [firmware-cyd28-st7789.bin](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.3.0/firmware-cyd28-st7789.bin) |

A full image erases the settings stored on the board.

To flash in Chrome or Edge, on Windows or macOS: download the image, open
[Espressif's web flasher](https://espressif.github.io/esptool-js/), set the baud rate to 460800, connect,
set the flash address to `0x0`, choose the file and click Program. Then unplug the board and plug it in again.

With esptool: `python -m esptool --chip esp32 --port <port> --baud 460800 write_flash 0x0 <file>`

- No port: use a USB data cable; on Windows install the [CH340 driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html).
- "Failed to connect": hold BOOT while flashing starts.
- White or black screen: try the other 2.8" image.

## 4" boards (E32R40T)

[firmware.bin, 2.2.0](https://github.com/xm0narch/desktop-duck-releases/releases/download/v2.2.0/firmware.bin). Installed ducks update by themselves.
