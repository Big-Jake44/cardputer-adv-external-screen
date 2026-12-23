# GhostESP v2.2.2 - Cardputer ADV TERM512 (Wired Hatters)

![GhostESP v2.2.2 main menu with wh_circle theme and the 67x71 Celtic knot](../../images/ghostesp-v2.2.2.png)

*320x240 screen preview render of the GhostESP main menu with the `wh_circle` theme and the final 67x71 Celtic knot. Not a hardware photo.*

## What it is

GhostESP **v2.2.2**, built for the M5Stack Cardputer ADV with the AREA512 / TERM512 external 320x240 SPI screen, with the Wired Hatters look.

Custom changes and fixes:

- **External screen support:** drives the TERM512 screen on the EXT header (CS GPIO 5, DC GPIO 6, RST GPIO 3, SCK GPIO 40, MOSI GPIO 14, MISO GPIO 39, shared with the microSD card on CS GPIO 12). The built-in Cardputer ADV screen is turned off at boot. Works without PSRAM.
- **Purple plasma, glowing ring:** with the `wh_circle` or `wh_legacy` theme, the background comes from a native 320x240 copy stored in flash, so the plasma, ring, planet and stars are smooth instead of drawn as 2x2 blocks.
- **67x71 Celtic knot embedded in flash:** the clean Celtic knot is stored in flash (`wh_circle_knot_80`, 67x71 visible pixels centered in an 80x80 image) and drawn at 1:1 inside the glowing ring, with about 10 px of space to the ring on every side. Because it lives in flash, it is always shown at full size, even when the Cardputer ADV (no PSRAM) cannot load the theme's large icon and would otherwise fall back to the tiny 32x32 icon.
- **Larger theme icons** on the 320x240 screen.
- **Purple Piper splash** background on boot.
- **Key-repeat fix:** stops a key (arrows, Enter, and so on) from repeating forever after it is released. Stale repeat events are dropped (`display_manager.c`), and lost key releases or keyboard FIFO overflows release any stuck keys (`m5stack_keyboard.c`).

## Files

| Screen | File | Type | SHA-256 |
|---|---|---|---|
| ILI9341 | `GhostESP_v2.2.2_CardputerADV_TERM512_ILI9341.bin` | App-only bin, install from SD with M5Launcher | `219783bc0a3a4c3c82bbf6462c5a34607d49d7deacc3dc331e395b20dfe1e21d` |
| ST7789 | `GhostESP_v2.2.2_CardputerADV_TERM512_ST7789.bin` | App-only bin, install from SD with M5Launcher | `28431a477831204e4827c9cd7fde15fec735c772bfc9b96600bf501a25d25f4c` |

Big's own AREA512 / TERM512 screen uses **ILI9341**.

## Themes

| File | SHA-256 |
|---|---|
| [`themes/ghostesp/wh_circle.gtheme`](../../themes/ghostesp/wh_circle.gtheme) | `bf272201401ea6403aa20b8b2d6743298eca0783d8585f189c8babcba84cb768` |
| [`themes/ghostesp/wh_legacy.gtheme`](../../themes/ghostesp/wh_legacy.gtheme) | `7de40d06653d67adbd9a1139a1dbf318c4bb9f51e2de975eb361f1c0838808ba` |

## Flashing (M5Launcher, SD card)

1. Flash [M5Launcher v3.1.0](../m5launcher/README.md) for your screen first, if it is not already installed.
2. Copy the GhostESP bin for your screen to the microSD card. Keep the original file name.
3. Copy `wh_circle.gtheme` and `wh_legacy.gtheme` to **`ghostesp/themes/`** on the SD card.
4. Put the card in the Cardputer ADV and boot into M5Launcher.
5. Choose **SD**, select the GhostESP bin, and install it.
6. In GhostESP, open the theme setting and pick `wh_circle` or `wh_legacy`.

## Notes

- **Theme install path:** `ghostesp/themes/` on the SD card.
- **15-theme listing cap:** the theme list holds at most 15 installed themes (`ASSET_PACK_INSTALLED_MAX` is 16, and one slot is used by "None"). If you have more theme files than that, some will not show in the list.
- **Updating the firmware bin:** the 67x71 knot is built into the firmware, and the theme files did not change. When you install a newer GhostESP bin, you do **not** need to delete the theme cache or copy the themes again.
- Keep the original `.bin` file names so a new bin can replace the old one on the SD card.
