# Bruce 1.17 - Cardputer ADV TERM512

![Bruce 1.17 Punk Bagpiper boot screen on the 320x240 external screen](../../images/bruce-1.17.png)

*320x240 preview of the Punk Bagpiper boot screen (`boot.jpg`) from the included Bruce theme. Not a hardware photo.*

## What it is

Bruce firmware **1.17**, built for the M5Stack Cardputer ADV with the AREA512 / TERM512 external 320x240 SPI screen.

Custom changes for the TERM512 screen:

- Drives the external screen on the EXT header: CS GPIO 5, DC GPIO 6, RST GPIO 3, SCK GPIO 40, MOSI GPIO 14, MISO GPIO 39 (shared with the microSD card, CS GPIO 12).
- External backlight is not GPIO controlled (BLK -1). The built-in screen is turned off at boot.
- Landscape 320x240 UI, BGR color order, set up for each controller (ILI9341 or ST7789).

## Files

| Screen | File | Type | SHA-256 |
|---|---|---|---|
| ILI9341 | `Bruce_1.17_CardputerADV_TERM512_ILI9341.bin` | Full merged image, flash at `0x0` | `1027a42ab07ea9d6cf6919bd17a0d72846f29a5451b1b18fabb59c31ff6b8472` |
| ST7789 | `Bruce_1.17_CardputerADV_TERM512_ST7789.bin` | Full merged image, flash at `0x0` | `dcca476e25a61ff7d7cbf813d4224dd2f8af581d646ead4e29204721adb187a7` |

These Bruce bins are **full merged images**: they start with the bootloader and partition table, and the app sits at `0x10000`. Big's own AREA512 / TERM512 screen uses **ILI9341**.

## Flashing

### Option A: from M5Launcher (SD card)

1. Flash [M5Launcher v3.1.0](../m5launcher/README.md) for your screen first.
2. Copy the Bruce bin for your screen to the microSD card. Keep the original file name.
3. Put the card in the Cardputer ADV and boot into M5Launcher.
4. Choose **SD**, select the Bruce bin, and install it.

### Option B: direct USB with esptool

Because the bin is a full image, it can also be written directly at `0x0`. This replaces whatever is on the device, including M5Launcher.

1. Connect the Cardputer ADV to the PC with a USB-C data cable.
2. Open PowerShell in the folder where you saved the bin.
3. Flash it (ILI9341 example, replace `COM5` with your port):

```powershell
py -m esptool --chip esp32s3 -p COM5 --baud 460800 write-flash 0x0 Bruce_1.17_CardputerADV_TERM512_ILI9341.bin
```

For an ST7789 screen use `Bruce_1.17_CardputerADV_TERM512_ST7789.bin` instead.

If flashing does not start, put the Cardputer ADV in download mode: switch it off, hold **G0**, plug in USB, then release **G0**.

## Theme: Bruce of the Isles 320x240 (Punk Bagpiper)

The folder [`themes/bruce/bruce_of_the_isles_320x240/`](../../themes/bruce/bruce_of_the_isles_320x240/) holds a 320x240 Bruce theme: `theme.json`, `boot.jpg`, and one image per menu (wifi, ble, rf, nrf, lora, fm, ir, ethernet, gps, rfid, files, interpreter, clock, others, wire, config, connect).

- `boot.jpg` is the **Punk Bagpiper** splash with the "Bruce — Predatory Firmware 1.17" label. Big confirmed on hardware that the label shows on boot.
- `boot.jpg` SHA-256: `98eae4e53de43bd118f384e716bd3e12f787a94ecce3ebdc8ae588f2e089b762`

To install it:

1. Copy the whole `bruce_of_the_isles_320x240` folder to the microSD card.
2. In Bruce open the theme settings, choose **SD Card**, then select `theme.json` inside that folder.
3. Restart Bruce to see the boot screen.

## Notes

- Keep the original `.bin` file names.
- If Bruce is powered down, plugging in USB-C power does not wake it by itself. Press reset to start it.
