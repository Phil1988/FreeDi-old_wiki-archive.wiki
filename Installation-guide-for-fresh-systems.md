### You are lucky! <br/>
Simply download the image file for your needs and flash it to your EMMC card or an USB flash drive.<br/>
Boot it.<br/>
Done.<br/>
<br/>
If your toolhead board and mainboard mcu is already on Klipper v0.12.0-289 there is nothing more to do.

If not, then follow the next parts.

### Whats in the box?
To understand what is included in my image, here is the list, what it is based on:
* Armbian-unofficial_24.2.0-trunk_Mkspi_bookworm_current_6.6.17
Installed is:
* kiauh v5.1 (v6 is in alpha state)
* Klipper v0.12.0-289
* Moonraker v0.9.2-6
* and everything you need for input shaping, wifi and of course the touch screen functionality.
<br/>
This makes it: <br/>

![image](https://github.com/user-attachments/assets/bf28afbb-8951-48b3-b1dd-7e5a17b6c321)


If your mainboard MCU and the toolhead is NOT on Klipper v0.12.0-289, you need to flash them.<br/>
These can be done by 2 ways:

# #1 The easy one:
Just take my pre compiled files and flash them.<br/>
You can find them in the [firmware section](https://github.com/Phil1988/FreeDi/tree/main/firmwares).<br/>
Make sure you get the version matching your klipper.<br/>
<br/>
## Flashing the Mainboard MCU:
1. Format a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized SD-cards will work if you create a partition not larger then 32GB).
2. Copy the „X_4.bin“ file to this SD-card.
3. Eject the microSD card from your computer.
4. Shut down your printer and wait at least 30sec.
5. Put the microSD card into the SD card slot of the printers mainboard.
6. Turn the printer on. The mainboard STM32F402 MCU will now be flashed (which takes about 10sec, but make sure to not turn it down before 1min… just in case).

## Flashing the THR toolhead:<br/>

### Put your Toolhead into "RP2 Boot" mode.
1. Remove the back cover of the tool head.<br/>
2. Press and hold the „boot“ button.<br/>
3. Press and release the „reset“ button.<br/>
4. Release the „boot“ button.<br/>
<br/>


Verify if its really in "RP2 Boot" mode. You can do this by:

````
lsusb
````

This means it is in boot mode:<br/>
![tut6_in_bootloaderMode](https://github.com/user-attachments/assets/09e31a84-29fc-4e62-a043-28d48f4221be)
<br/>
This means it NOT in boot mode:<br/>
![tut6_not_in_bootloaderMode](https://github.com/user-attachments/assets/d9daf481-5251-4bc2-aa37-ff91c5910c0a)
<br/>

Run lsblk and see if you can find a partition at 128MB size:

````
lsblk
````
This means it is in boot mode and the partition is "sda1":<br/>
![tut5](https://github.com/user-attachments/assets/e47ee4df-06df-4950-8bc0-59f75cb93a15)<br/>
<br/>
This means it NOT in boot mode:<br/>
![tut2 8](https://github.com/user-attachments/assets/20a19fd9-cfd4-40c9-8d9d-e7ee38d802a6)<br/>
if thats the case, go back to step 1.<br/><br/>

### Flashing the firmware to the toolhead.<br/>
5. Find the file Toolhead_RP2040.uf2 from the [firmware section](https://github.com/Phil1988/FreeDi/tree/main/firmwares) matching your Klipper version.<br/>
6. Download it.<br/>
7. Use your favourite program to copy this file to the ~/X3seriesLCD folder of your printer (eg. WinSCP).<br/>
8. Flash the toolhead by run:<br/>

````
sudo cp ~/X3seriesLCD/Toolhead_RP2040.uf2 /dev/sda1
````
9. Shut the system down (sudo shutdown) and shut it off (switch off).
10. Wait a few seconds and turn the printer on.


## #2 Compile it on your own: