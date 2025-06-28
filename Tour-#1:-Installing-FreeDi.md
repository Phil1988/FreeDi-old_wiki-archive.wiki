# Who's this guide for?<br/>

Basically for everyone who wants to enjoy FreeDi >= v2.00 😊 <br>
It is a beginners friendly step by step guide to convert a original stock (and non-stock) system to a FreeDi printer.


### **Before we begin, a kind note:**  
**If you arrived here via a direct link from another website/social media,**  
**please be aware that this is just a part of the full guide.**  
**I encourage you to check out the complete [wiki](https://github.com/Phil1988/FreeDi/wiki) and learn more about [FreeDi](https://github.com/Phil1988/FreeDi) :)**


# Let's start! <br/>

I have prepared a full image ready to go for you.<br>
Its a fresh and clean system to make it as simple for you as I can.

## Whats in the box?
To understand what is included in my image, here is the list, what it is based on:
* Armbian bookworm 25.02.0 with kernel 6.5.65
* Klipper v0.13.0-154
* Moonraker v0.9.3
* Mainsail v2.14
* kiauh v6
* Crowsnest v4.1.12 (with preinstalled stock camera settings)
* FreeDi v2.00 
* latest katapult and st-flash (as date of writing)
* Preinstalled klipper configs for all supported printers
* Preinstalled and configured packages/background software/requirements (eg. getting ttyS2 working)
* Preinstalled wifi drivers for all wifi modules Qidi ships these printers
* Everything you need for input shaping and of course the touch screen functionality.
* no klippain-shaketune or other advanced things.

### Storage footprint
After flashing, the image the system occupies **≈ 4.3 GB** of the 8 GB eMMC, <br>
leaving you with **≈ 2.6 GB free** (≈ 39 % of the total capacity). 
<br><br>

Users with a larger 32GB EMMC (Q1 Pro / Plus4 or an aftermarket upgrade) can expand the filesystem <br>
—> this will give you **≈ 27.7 GB** of usable space!<br>
The image is this small to provide one image for all of you (no matter what sized EMMCs you have).


# Installing FreeDi v2.00+
## Flashing klipper
Extract the *.rar archive provided in the release section.<br>
You will receive the following files:
 - a flashable *.img file for your EMMC
 - a klipper firmware file named `qd_mcu.bin`
 - a klipper firmware file named `X_4.bin`


## Flashing the Mainboard MCU:
1. Format a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized microSD cards will work if you create a partition not larger then 32GB).
2. **Copy the Required File:**
   - **X3 Series Users:** Copy the `X_4.bin` file to a microSD card.
   - **Q1 Pro and Plus4 Users:** Copy the `qd_mcu.bin` file to a microSD card.
3. Eject the microSD card from your computer.
4. Shut down your printer and wait at least 30sec.
5. Put the microSD card into the microSD card slot of the printers mainboard.
6. **You can now head to the next step "Flashing the operating system" to do both simultaniously (recommended)**

7. (Optional) Turn the printer on. The mainboard STM32F402 MCU will now be flashed (which takes about 10sec, but make sure to not turn it down before 1min… just in case).
9. (Optional) Turn off the printer and remove the microSD card if desired.<br> 
  You can verify that the firmware was successfully flashed, if the file on the microSD card has been renamed from **X_4.bin** to **X_4.CUR**.

# Flashing the operating system (OS) image:
### Preparation:
1. Make sure your printer is off.
2. Remove the EMMC from your printer.
1. Take the FreeDi_v2.00_25.02_6.6.65_beta.img that you just extracted from the *.rar file.<br/>
2. Flash the *.img file to your EMMC card or an USB flash drive (eg. by using Win32DiskImager, balenaEtcher or a similar tool).
3. Insert the EMMC/USB drive to your printer.

### Mandatory side quest for Q1 Pro users:
Please prepare your toolhead before proceeding like in this guide:
https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Q1-Pro)

### Mandatory side quest for Plus4 users:
Please prepare your toolhead before proceeding like in this guide:
https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Plus4)

### Turn the printer on:
1. Turn on the printer. It will boot the new operating system with all the software and configs I prepared.<br>
  Additionally (if this is the first start with the microSD inserted) the mainboard STM32F402 MCU will be flashed with the precompiled klipper I provided.<br/>
2. Done.<br/>

The whole operating system with the required software is now on your printer.<br>

# The first boot:

When the system boots, it will start my FreeDi software.<br>
This will detect your display model and its installed firmware.<br>
By doing so, it will identify that the firmware is not suitable and automatically flash my latest screen firmware that matches your display.<br>
This normally takes ~4min (which is a lot faster then the official 30-40min updates from Qidi).<br>
When finished, it will welcome you with an on-screen installation wizzard 🧙 <br>

![image](https://github.com/user-attachments/assets/c32959e1-8512-4843-a1e1-f94870a55719)


Note: It can happen that the flash process gets stuck. <br>
If you dont see the uploaded bytes conting up for more then a few seconds, you can consider it as freezed.
This problem is known and is likely caused by a serial overload during the flash process. <br>
In this case, please simply switch off the printer and switch it on again. (It sometimes can need multiple attempts).


# Creating the "perfect match" with your hardware
Your operating system, mainboard MCU and screen are now set up.<br> 
Next, we need to ensure that the toolhead is running the same klipper version and adjust the printer configuration to match your specific hardware.<br>

Luckily, I put my buddy "Wizard" on to the system, which provides a full on-screen setup.
It will guide you though these menues:
* Select your language
* Selecting the printer model
* Installing the printer model - this will install the right klipper configs and macros I created for your printer
* Setting the toolhead ID - this will look for your toolhead ID and insert it for you like magic ✨
* Showing your ethernet IP address if connected
* Wifi connection display - all stock wifi modules being alreade preinstalled and work out of the box
* Summerize your connection status and providing QR-Codes for quick access via your phone
* Guiding you to flash the toolhead with the katapult bootloader and klipper. 
  * For the X3-series it will work fully automatic. 
  * Q1 Pro and Plus4 users: Make sure you followed the "side quest" and the USB<->toolhead connection is prepared :) 

[Note for Q1 Pro and Plus4 users]: It took days for me and some helpers to find a easier way, but there is really no other way to avoid this "side quest" because the installed firmware doesnt allow it to be flashed differently.

## Thats it!
The Wizard should do everything needed to install klipper and the right printer config for you.<br>

## Next:
I recommend doing the "First Steps" that you will find on the sidebar of this wiki. <br>
It shows you how you can level the bed, calibrate the z-offset and do all the important "one time only" tasks that you should do for the best print results and the best user experience.

Happy printing 😊