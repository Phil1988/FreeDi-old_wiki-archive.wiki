# Who's this guide for?<br/>

This guide is for users who:
* Have a stock printer with stock software or
* Dont have an open armbian system with mainline klipper or
* Want to start with a fresh system to make it from scratch

If you followed my guide for an open armbian system with mainline klipper ([FreeQIDI](https://github.com/Phil1988/FreeQIDI)) already, <br>
and you just want to add the screen functionality, please head over to my [Installation guide for existing systems](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-existing-systems).

# You are lucky! <br/>

I have prepared a full image ready to go for you.<br>
Its a fresh and clean system to make it as simple for you as I can.

# Whats in the box?
To understand what is included in my image, here is the list, what it is based on:
* Armbian-unofficial_24.2.0-trunk_Mkspi_bookworm_current_6.6.17
Installed is:
* kiauh v5.1 (v6 is in alpha state)
* Klipper v0.12.0-289
* Moonraker v0.9.2-6
* and everything you need for input shaping, wifi and of course the touch screen functionality.
* no crowsnest, klippain-shaketune or other things. Simply a pure basis for everyone

This makes it: <br/>
![image](https://github.com/user-attachments/assets/bf28afbb-8951-48b3-b1dd-7e5a17b6c321)
On a 8GB EMMC.


# Flashing the operating system (OS) image:
1. Simply download the image file for your needs and flash it to your EMMC card or an USB flash drive (eg. by using balenaEtcher or a similar tool).<br/>
You can find the full image at the [releases section](https://github.com/Phil1988/FreeDi/releases/).<br>
The initial release can be found here:
[https://github.com/Phil1988/FreeDi/releases/tag/v1.00](https://github.com/Phil1988/FreeDi/releases/tag/v1.00)
2. Insert the EMMC/USB drive to your printer and start it.<br/>
3. Done.<br/>

The whole operating system with [all the software](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-fresh-systems#whats-in-the-box) is now on your printer.<br>
As the firmware if your screen can currently only communicate with the stock operating system, you will see this now on your screen:<br>
![image](https://github.com/user-attachments/assets/88482a6b-3487-40d0-b19e-692a14d569e1)
<br>
Dont worry, this is totally fine!<br>
We will flash the screen with my firmware to make it work with an official and unmodified klipper.<br>

# Flashing the display:

To flash the display firmware, you will need a FAT32 formatted sd card.<br>

1. Take the [matching](https://github.com/Phil1988/FreeDi/wiki/Interaction-between-software-and-the-display) firmware from the [screen_firmwares directory](https://github.com/Phil1988/FreeDi/tree/main/screen_firmwares)<br>
([unsure which one to use?](https://github.com/Phil1988/FreeDi/wiki/Which-screen-firmware-should-I-use%3F))<br>
2. Copy the *.tft file to the sd card.<br>
3. Make sure there is only the *.tft file on the sd card.<br>
4. Switch off the printer.<br>
5. Insert the sd card into the screens sd slot.<br>
It is located on the backside of the screen and a bit hidden at the first sight.<br>
You can see it "from the inside" of your print volume.<br>
6. Turn the printer on.<br>
7. The screen will tell you that its flashing - wait patiently untill "updated successed" is visible. (not a typo)<br>
8. Switch off the printer.<br>
9. Remove the sd card.<br>
</details>

# Creating the "perfect match" with your hardware
Your operating system and screen are now set up.<br> 
Next, we need to ensure that the subsystems (mainboard MCU and toolhead) are running the same Klipper version and adjust the configuration to match your specific hardware.<br>

Open the Mainsail UI of your printer with a browser by entering the printer's IP address.<br>
Don't use the modified port (10088) that you might be used to from the stock machine. <br>
Then go to the "MACHINE" section:<br>
![image](https://github.com/user-attachments/assets/52c259ee-a369-45b1-b959-2c339ed4745f)

On the right side you will find your current Klipper versions for the MCU, the toolhead (MKS_THR) and also the host:<br>
![image](https://github.com/user-attachments/assets/9c06bb24-65bb-4696-80a1-1fc8a62d9206)

You will also see a hint, that your printer cant find the toolhead (MKS_THR):<br>
![image](https://github.com/user-attachments/assets/95cd08c0-0ed1-43ae-9b1a-a91b01af4855)
<br>
Dont worry, that is completely OK!<br>
It simply says it cant find your toolhead by the default ID I set as placeholder.<br>
In the next steps, we will adjust your printer config to match the unique ID of your toolhead.<br>
<br>
Depending on hardware setup and liking, choose one of the following guides:<br>

## #1 Your mainboard MCU and the toolhead are on Klipper v0.12.0-289 already?
<details>
  <summary>Yes, its on Klipper v0.12.0-289</summary>

To finish your configuration, we need find the unique ID of your toolhead and insert it to your printer.cfg.

1. SSH to your printer (eg. via putty) and run the command:<br>
`ls /dev/serial/by-id/*`<br>
Note the device ID which will be printed like:<br>
![image](https://github.com/user-attachments/assets/812de1cf-eec4-444e-b009-eb58c3d10a97)

2. Connect to your printer via your favorite browser and replace the ID in the [mcu MKS_THR] section of the printer.cfg with the one you got before:<br>
![image](https://github.com/user-attachments/assets/8d7d9c47-9518-4ab0-b9b7-e03b3edfaa87)
<br>
You are done :)<br>
Happy printing!<br>
</details>


## #2 Your mainboard MCU and the toolhead are NOT on Klipper v0.12.0-289 <br>- and you want it the easy way?
<details>
  <summary>Yes please, go easy on me!</summary>
<br>
To make it easy for you, I pre-compiled files for your subsystems.<br>
Please download and flash them.<br>
You can find them in the  

[mainboard_and_toolhead_firmwares section](https://github.com/Phil1988/FreeDi/tree/main/mainboard_and_toolhead_firmwares).<br>
Make sure you get the version matching your Klipper.<br>

You will finde a Toolhead_RP2040.uf2 for the toolhead and a X_4.bin for the mainboard MCU:<br>
![image](https://github.com/user-attachments/assets/20176cb6-4e01-4af9-99d2-60b75683827a)
<br/>

## Flashing the Mainboard MCU:
1. Format a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized SD-cards will work if you create a partition not larger then 32GB).
2. Copy the „X_4.bin“ file to this SD-card.
3. Eject the microSD card from your computer.
4. Shut down your printer and wait at least 30sec.
5. Put the microSD card into the SD card slot of the printers mainboard.
6. Turn the printer on. The mainboard STM32F402 MCU will now be flashed (which takes about 10sec, but make sure to not turn it down before 1min… just in case).

## Flashing the THR toolhead:<br/>

1. SSH to your printer (eg. via putty) and run the command 
`ls /dev/serial/by-id/*`
Note the device ID which will be printed like:
![image](https://github.com/user-attachments/assets/812de1cf-eec4-444e-b009-eb58c3d10a97)

2. Connect to your printer via your favorite browser and replace the ID in the [mcu MKS_THR] section of the printer.cfg with the one you got before:
![image](https://github.com/user-attachments/assets/8d7d9c47-9518-4ab0-b9b7-e03b3edfaa87)


### Put your Toolhead into "RP2 Boot" mode.
3. Remove the back cover of the tool head.<br/>
4. Press and hold the „boot“ button.<br/>
5. Press and release the „reset“ button.<br/>
6. Release the „boot“ button.<br/>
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
7. Find the file Toolhead_RP2040.uf2 from the [firmware section](https://github.com/Phil1988/FreeDi/tree/main/firmwares) matching your Klipper version.<br/>
8. Download it.<br/>
9. Use your favourite program to copy this file to the ~/X3seriesLCD folder of your printer (eg. WinSCP).<br/>
10. Flash the toolhead by run:<br/>

````
sudo cp ~/X3seriesLCD/Toolhead_RP2040.uf2 /dev/sda1
````
11. Shut the system down (sudo shutdown) and shut it off (switch off).<br/>
12. Wait a few seconds and turn the printer on.<br/>
<br/>
As the final step, you need to flash the display.<br>

## Flashing the display:
Please head over to the next chapter:<br>
https://github.com/Phil1988/FreeDi/wiki/Flashing-the-display

</details>

## #3 You are a hardliner and want to compile it on your own?
<details>
  <summary>Yessir, I want it the hard way!</summary>
  
## Compiling the toolhead firmware
Run:

````
cd ~/klipper
make menuconfig
````
set it according to this:<br/>
![tut1](https://github.com/user-attachments/assets/4839e162-2942-4430-837f-2cc7fa32c0bb)<br/>
save with q<br/>
<br/>
Run:

````
make clean
make -j4
````

### Flashing the tool head
Bring the toolhead into "RP2 Boot" mode (check the easy section how to do that).<br/>
Check the partition with lsblk - in my case "sda1".<br/>
Run the following command adjusted to the partition you found.

````
sudo cp ~/klipper/out/klipper.uf2 /dev/sda1
````

## Compiling the mainboard mcu firmware
Run:

````
cd ~/klipper
make menuconfig
````
set it according to this:<br/>
![tut6](https://github.com/user-attachments/assets/142b1897-958f-4ccd-9d8c-c791de0ca6e2)<br/>
save with q<br/>
<br/>
Run:

````
make clean
make -j4
````
This will generate a **„klipper.bin“** file in the /home/mks/klipper/out/ folder.<br/>
Use your favourite program to get this file onto your computer (I am using WinSCP).<br/>
Rename it to „X_4.bin“ and flash it like in the easy section.<br/>
<br/>
As the final step, you need to flash the display.<br>

## Flashing the display:
Please head over to the next chapter:<br>
https://github.com/Phil1988/FreeDi/wiki/Flashing-the-display
</details>