As further development occurs, new firmware versions will be released with new features and fixes.

New firmware will be released as a .hex file and can be found in the [Releases](https://github.com/davisonaudio/HapticInstrumentWorkshop/releases) page of the main GitHub repository, along with any version notes.

The file can be uploaded to the Teensy 4.0 using [Teensy Loader](https://www.pjrc.com/teensy/loader.html).

# Update Procedure

1. Download [Teensy Loader](https://www.pjrc.com/teensy/loader.html) for your operating system (Mac, Windows, or Ubuntu Linux).

2. Download the appropriate .hex file from the latest [release](https://github.com/davisonaudio/HapticInstrumentWorkshop/releases).

3. Plug in your Teensy 4.0 board to your computer via USB (external 9V power not required).

4. Open the Teensy Loader application and (once open) press the boot button (shown below) on the Teensy 4.0 board to enter the boot loader

[[/images/teensyBootloaderButton.jpg|alt=Teensy 4.0 Bootloader button]]

5. Select "Open HEX File" (top left button) and browse to the downloaded .hex file.

[[/images/TeensyLoaderOpenHexScreenshot.png|alt=Teensy Loader Open HEX File Screenshot]]

6. Click "Program" and then, once it is finished, click "Reboot".

7. Check your board is working as expected and displaying the correct version number in a serial monitor or using the [control panel website](https://davisonaudio.github.io/HapticInstrumentWorkshop/). All done!