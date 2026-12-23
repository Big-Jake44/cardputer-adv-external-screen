# Cardputer ADV External Screen (AREA512 / TERM512)

Firmware builds and themes for the **M5Stack Cardputer ADV** with the **AREA512 / TERM512 external 320x240 SPI screen**.

Every build comes in two variants, one for each screen controller:

- **ILI9341** - the panel Big uses on his own AREA512 / TERM512 screen.
- **ST7789** - for TERM512 screens that use the ST7789 controller.

All five builds were tested by Big on hardware.

## Which screen do I have?

Pick the variant that matches your external screen's controller. If you are not sure, start with the ILI9341 build. If the colors or orientation look wrong, try the ST7789 build.

## Pinout (Cardputer ADV EXT header)

| Signal | GPIO | Notes |
|---|---|---|
| CS | GPIO 5 | External screen chip select |
| DC | GPIO 6 | Data / command |
| RST | GPIO 3 | Reset |
| SCK | GPIO 40 | Shared SPI bus |
| MOSI | GPIO 14 | Shared SPI bus |
| MISO | GPIO 39 | Shared SPI bus, shared with the microSD card |
| microSD CS | GPIO 12 | Shares SCK / MOSI / MISO with the screen |
| BLK | -1 | Backlight is not controlled by a GPIO |

- The Cardputer ADV's **built-in ST7789V2 screen is turned off at boot**. Its backlight (GPIO 38) is driven low, so only the external screen is used.
- The Cardputer ADV has **no PSRAM**. These builds are made to run without it.

## Builds

The images below are **320x240 screen preview renders** made from each build's own screen code and artwork. They are not photos of the hardware.

| Build | Preview | ILI9341 file | ST7789 file | Details |
|---|---|---|---|---|
| M5Launcher v3.1.0 | ![M5Launcher](images/m5launcher-v3.1.0.png) | `Launcher_v3.1.0_CardputerADV_TERM512_ILI9341_merged_0x0.bin` | `Launcher_v3.1.0_CardputerADV_TERM512_ST7789_merged_0x0.bin` | [firmware/m5launcher](firmware/m5launcher/README.md) |
| Bruce 1.17 | ![Bruce](images/bruce-1.17.png) | `Bruce_1.17_CardputerADV_TERM512_ILI9341.bin` | `Bruce_1.17_CardputerADV_TERM512_ST7789.bin` | [firmware/bruce](firmware/bruce/README.md) |
| GhostESP v2.2.2 | ![GhostESP](images/ghostesp-v2.2.2.png) | `GhostESP_v2.2.2_CardputerADV_TERM512_ILI9341.bin` | `GhostESP_v2.2.2_CardputerADV_TERM512_ST7789.bin` | [firmware/ghostesp](firmware/ghostesp/README.md) |
| ESP32Marauder v1.21.1 | ![Marauder](images/marauder-v1.21.1.png) | `Marauder_v1.21.1_CardputerADV_TERM512_ILI9341.bin` | `Marauder_v1.21.1_CardputerADV_TERM512_ST7789.bin` | [firmware/marauder](firmware/marauder/README.md) |
| Matrix Digital Rain | ![Matrix Digital Rain](images/matrix-digital-rain.png) | `MatrixRain_CardputerADV_TERM512_ILI9341.bin` | `MatrixRain_CardputerADV_TERM512_ST7789.bin` | [firmware/matrix-digital-rain](firmware/matrix-digital-rain/README.md) |

### SHA-256

| File | SHA-256 |
|---|---|
| `firmware/m5launcher/Launcher_v3.1.0_CardputerADV_TERM512_ILI9341_merged_0x0.bin` | `7b3e9c55d863a1c4dcf02269dbbd1415dc89b5fedbd2b287f3ced6ac2ab16bd6` |
| `firmware/m5launcher/Launcher_v3.1.0_CardputerADV_TERM512_ST7789_merged_0x0.bin` | `c2bf77e0958a091b5e0d5af89539c5d36df024b7ee18b85153b915f2670276e0` |
| `firmware/bruce/Bruce_1.17_CardputerADV_TERM512_ILI9341.bin` | `1027a42ab07ea9d6cf6919bd17a0d72846f29a5451b1b18fabb59c31ff6b8472` |
| `firmware/bruce/Bruce_1.17_CardputerADV_TERM512_ST7789.bin` | `dcca476e25a61ff7d7cbf813d4224dd2f8af581d646ead4e29204721adb187a7` |
| `firmware/ghostesp/GhostESP_v2.2.2_CardputerADV_TERM512_ILI9341.bin` | `219783bc0a3a4c3c82bbf6462c5a34607d49d7deacc3dc331e395b20dfe1e21d` |
| `firmware/ghostesp/GhostESP_v2.2.2_CardputerADV_TERM512_ST7789.bin` | `28431a477831204e4827c9cd7fde15fec735c772bfc9b96600bf501a25d25f4c` |
| `firmware/marauder/Marauder_v1.21.1_CardputerADV_TERM512_ILI9341.bin` | `73586f33274a8eda105d7e4f1e539d0255aef82ce9dd20991cd89e1912e7a0d1` |
| `firmware/marauder/Marauder_v1.21.1_CardputerADV_TERM512_ST7789.bin` | `c7212f7755488fab9821b543ffa160489db5d041f06862280b554c7c323caa3b` |
| `firmware/matrix-digital-rain/MatrixRain_CardputerADV_TERM512_ILI9341.bin` | `8b286a71956901b8853637a411675aaf487371a9422ce5e7118010b52fc7adaf` |
| `firmware/matrix-digital-rain/MatrixRain_CardputerADV_TERM512_ST7789.bin` | `5351987ad2f3105af5fe4f96c866b088cb8fad40ec6ea1ab6e15dc187dfa7962` |
| `themes/ghostesp/wh_circle.gtheme` | `bf272201401ea6403aa20b8b2d6743298eca0783d8585f189c8babcba84cb768` |
| `themes/ghostesp/wh_legacy.gtheme` | `7de40d06653d67adbd9a1139a1dbf318c4bb9f51e2de975eb361f1c0838808ba` |

Every firmware and theme file is also listed in [SHA256SUMS.txt](SHA256SUMS.txt).

## Quick start

1. **Flash M5Launcher first** over USB. The Launcher bins are full images written at address `0x0`. See [firmware/m5launcher](firmware/m5launcher/README.md).
2. **Copy the app bins to the microSD card.** GhostESP, ESP32Marauder and Matrix Digital Rain are app-only bins that M5Launcher installs from the SD card. Bruce 1.17 is a full `0x0` image; see [firmware/bruce](firmware/bruce/README.md).
3. In M5Launcher choose **SD**, pick the bin, and install it.
4. To go back to M5Launcher, use that firmware's own way back (Matrix Digital Rain: press **R** or **Esc**), or reset.

## File names

- Keep the **exact original `.bin` file names**. They are the names used on the SD card, so a new version can simply replace the old file.
- This repo has **no combined zip**. Download each file on its own.

## Themes

- GhostESP: [`themes/ghostesp/wh_circle.gtheme`](themes/ghostesp/wh_circle.gtheme) and [`themes/ghostesp/wh_legacy.gtheme`](themes/ghostesp/wh_legacy.gtheme). Copy them to `ghostesp/themes/` on the SD card.
- Bruce: [`themes/bruce/bruce_of_the_isles_320x240/`](themes/bruce/bruce_of_the_isles_320x240/), a 320x240 theme with the Punk Bagpiper `boot.jpg` ("Bruce — Predatory Firmware 1.17" label).

## Repository layout

```
firmware/
  m5launcher/          M5Launcher v3.1.0 (ILI9341 + ST7789) + README
  bruce/               Bruce 1.17 (ILI9341 + ST7789) + README
  ghostesp/            GhostESP v2.2.2 (ILI9341 + ST7789) + README
  marauder/            ESP32Marauder v1.21.1 (ILI9341 + ST7789) + README
  matrix-digital-rain/ Matrix Digital Rain (ILI9341 + ST7789) + README
themes/
  ghostesp/            wh_circle.gtheme, wh_legacy.gtheme
  bruce/               bruce_of_the_isles_320x240/
images/                320x240 preview for each build
SHA256SUMS.txt
```
