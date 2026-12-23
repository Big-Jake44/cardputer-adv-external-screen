# Matrix Digital Rain - Cardputer ADV TERM512

![Matrix Digital Rain on the 320x240 external screen](../../images/matrix-digital-rain.png)

*320x240 screen preview render, made with the glyph and color code from the app's own source. Not a hardware photo.*

## What it is

A standalone **Matrix Digital Rain** app for the M5Stack Cardputer ADV with the AREA512 / TERM512 external 320x240 SPI screen. Green "code rain" falls down the screen in 5x7 Matrix-style glyphs.

Custom changes:

- Draws on the external 320x240 screen in landscape, using the same panel setup as the verified M5Launcher TERM512 build. ILI9341 runs at 20 MHz and ST7789 at 40 MHz, each with its own rotation offset.
- The microSD chip select (GPIO 12) is deselected before drawing, because the card shares the SPI bus with the screen. The built-in Cardputer ADV screen is turned off at boot.
- Uses the Cardputer ADV keyboard (TCA8418).
- Runs without PSRAM.

## Files

| Screen | File | Type | SHA-256 |
|---|---|---|---|
| ILI9341 | `MatrixRain_CardputerADV_TERM512_ILI9341.bin` | App-only bin, install from SD with M5Launcher | `8b286a71956901b8853637a411675aaf487371a9422ce5e7118010b52fc7adaf` |
| ST7789 | `MatrixRain_CardputerADV_TERM512_ST7789.bin` | App-only bin, install from SD with M5Launcher | `5351987ad2f3105af5fe4f96c866b088cb8fad40ec6ea1ab6e15dc187dfa7962` |

Big's own AREA512 / TERM512 screen uses **ILI9341**.

## Flashing (M5Launcher, SD card)

1. Flash [M5Launcher v3.1.0](../m5launcher/README.md) for your screen first, if it is not already installed.
2. Copy the Matrix Digital Rain bin for your screen to the microSD card. Keep the original file name.
3. Put the card in the Cardputer ADV and boot into M5Launcher.
4. Choose **SD**, select the Matrix bin, and install it.

## Controls

| Key | Action |
|---|---|
| Space / Enter | Pause / resume |
| `+` / `=` / `;` (up) | Faster |
| `-` / `_` / `.` (down) | Slower |
| C | Next color theme: Matrix Green, Cyan Ice, Amber, Crimson, Purple, Rainbow |
| D | Toggle density (normal 8x8 cells, dense 5x8 cells) |
| R / Esc / DEL | Reboot back to the launcher |

A short hint with these controls appears at the bottom of the screen when it starts or when a key is pressed.
