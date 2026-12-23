# M5Launcher v3.1.0 - Cardputer ADV TERM512

![M5Launcher v3.1.0 main menu on the 320x240 external screen (preview render)](../../images/m5launcher-v3.1.0.png)

*320x240 screen preview render of the M5Launcher main menu, drawn from the launcher's own `drawMainMenu` layout. Not a hardware photo. The header shows "Launcher dev" because that is the version string compiled into this build.*

## What it is

M5Launcher (bmorcelli Launcher) v3.1.0, built for the M5Stack Cardputer ADV with the AREA512 / TERM512 external 320x240 SPI screen. It is the boot menu that installs and launches the other builds in this repo (Bruce, GhostESP, ESP32Marauder, Matrix Digital Rain) from the microSD card.

Custom changes for the TERM512 screen:

- Drives the external screen on the EXT header: CS GPIO 5, DC GPIO 6, RST GPIO 3, SCK GPIO 40, MOSI GPIO 14, MISO GPIO 39. The microSD card (CS GPIO 12) shares the same SPI bus.
- The external backlight is not GPIO controlled (BLK -1). The built-in Cardputer ADV screen backlight (GPIO 38) is driven low at boot.
- Panel timing and rotation match the AREA512 setup for each controller: ILI9341 at 20 MHz, ST7789 with its own rotation offset.
- Landscape 320x240 layout, BGR color order, no color inversion.

## Files

| Screen | File | Type | SHA-256 |
|---|---|---|---|
| ILI9341 | `Launcher_v3.1.0_CardputerADV_TERM512_ILI9341_merged_0x0.bin` | Full merged image, flash at `0x0` | `7b3e9c55d863a1c4dcf02269dbbd1415dc89b5fedbd2b287f3ced6ac2ab16bd6` |
| ST7789 | `Launcher_v3.1.0_CardputerADV_TERM512_ST7789_merged_0x0.bin` | Full merged image, flash at `0x0` | `c2bf77e0958a091b5e0d5af89539c5d36df024b7ee18b85153b915f2670276e0` |

Big's own AREA512 / TERM512 screen uses **ILI9341**.

## Flashing (USB, esptool)

M5Launcher is a full image that includes the bootloader and partition table, so it is written over USB at address `0x0`.

1. Download the bin for your screen and keep its original file name.
2. Connect the Cardputer ADV to the PC with a USB-C data cable.
3. Open PowerShell in the folder where you saved the bin.
4. Find the COM port in Device Manager (Ports), for example `COM5`.
5. Flash it (ILI9341 example, replace `COM5` with your port):

```powershell
py -m esptool --chip esp32s3 -p COM5 --baud 460800 write-flash 0x0 Launcher_v3.1.0_CardputerADV_TERM512_ILI9341_merged_0x0.bin
```

For an ST7789 screen use `Launcher_v3.1.0_CardputerADV_TERM512_ST7789_merged_0x0.bin` instead.

If flashing does not start, put the Cardputer ADV in download mode: switch it off, hold the **G0** button, plug in USB, then release **G0**. Then run the command again.

6. When it finishes, press reset. M5Launcher should appear on the external screen.

## Installing the other builds from the SD card

1. Copy the app bin (GhostESP, ESP32Marauder or Matrix Digital Rain) to the microSD card. Keep the original file name.
2. Put the card in the Cardputer ADV and boot into M5Launcher.
3. Choose **SD**, select the bin, and install it.

## Notes

- Use the same screen variant (ILI9341 or ST7789) for M5Launcher and for the apps you install.
- Keep the original file names so updated bins can replace older ones directly.
