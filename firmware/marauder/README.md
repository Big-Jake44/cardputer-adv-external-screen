# ESP32Marauder v1.21.1 - Cardputer ADV TERM512

![ESP32Marauder v1.21.1 WiFi menu with the large bold font](../../images/marauder-v1.21.1.png)

*320x240 screen preview render of the WiFi menu with the large 12pt bold font. Not a hardware photo.*

## What it is

ESP32Marauder **v1.21.1**, built for the M5Stack Cardputer ADV with the AREA512 / TERM512 external 320x240 SPI screen.

Custom changes and fixes:

- **External screen support:** drives the TERM512 screen on the EXT header (CS GPIO 5, DC GPIO 6, RST GPIO 3, SCK GPIO 40, MOSI GPIO 14, MISO GPIO 39). The microSD card shares that SPI bus, and the firmware reuses the screen's SPI bus for the SD card.
- **Built-in screen off:** at boot the built-in Cardputer ADV screen backlight (GPIO 38) is driven low and the built-in ST7789V2 is put to sleep.
- **Orientation fix:** the ILI9341 and ST7789 builds use the rotation that shows the picture upright on the external screen, matching the other TERM512 builds.
- **Large bold menu font:** menus use **FreeSansBold12pt7b** (17 px capital letters) in 27 px rows with 1 px gaps, **7 rows per page**, starting at y=40.

## Files

| Screen | File | Type | SHA-256 |
|---|---|---|---|
| ILI9341 | `Marauder_v1.21.1_CardputerADV_TERM512_ILI9341.bin` | App-only bin, install from SD with M5Launcher | `73586f33274a8eda105d7e4f1e539d0255aef82ce9dd20991cd89e1912e7a0d1` |
| ST7789 | `Marauder_v1.21.1_CardputerADV_TERM512_ST7789.bin` | App-only bin, install from SD with M5Launcher | `c7212f7755488fab9821b543ffa160489db5d041f06862280b554c7c323caa3b` |

Big's own AREA512 / TERM512 screen uses **ILI9341**.

## Flashing (M5Launcher, SD card)

1. Flash [M5Launcher v3.1.0](../m5launcher/README.md) for your screen first, if it is not already installed.
2. Copy the Marauder bin for your screen to the microSD card. Keep the original file name.
3. Put the card in the Cardputer ADV and boot into M5Launcher.
4. Choose **SD**, select the Marauder bin, and install it.

## Notes

- **The large menu font is intentional.** It makes the menus easier to read on the external screen. Because the rows are taller, menus show 7 entries per page instead of 10. Big checked it on both the ILI9341 and ST7789 screens.
- The top status bar and banner still use the small built-in font.
- Keep the original `.bin` file names so a new bin can replace the old one on the SD card.
