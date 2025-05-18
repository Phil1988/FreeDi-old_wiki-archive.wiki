# Who's this guide for?<br/>

This guide is for users who:
* Have a stock printer with stock software or
* Dont have an open armbian system with mainline klipper or
* Want to start with a fresh system to make it from scratch

If you followed my guide for an open armbian system with mainline klipper ([FreeQIDI](https://github.com/Phil1988/FreeQIDI)) already, <br>
and you just want to add the screen functionality, please head over to my [Installation guide for open systems](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-existing-systems).
<br>
### **Before we begin, a kind note:**  
**If you arrived here via a direct link from another website/social media,**  
**please be aware that this is just a part of the full guide.**  
**I encourage you to check out the complete [guide](https://github.com/Phil1988/FreeDi/wiki/Installation-guide) and learn more about [FreeDi](https://github.com/Phil1988/FreeDi) :)**


# You are lucky! <br/>

I have prepared a full image ready to go for you.<br>
Its a fresh and clean system to make it as simple for you as I can.

# Whats in the box?
To understand what is included in my image, here is the list, what it is based on:
* Armbian bookworm 25.02.0 with kernel 6.5.65
Installed is:
* kiauh v6
* Klipper v0.13.0-110
* Moonraker v0.9.3
* Crowsnest v4.1.12 (with preinstalled stock camera)
* FreeDi v2.00 
* latest katapult and st-flash (as date of writing)
* Preinstalled klipper configs for all supported printers
* Preinstalled and configured packages/background software/requirements (eg. getting ttyS2 working)
* Preinstalled wifi drivers for all wifi modules Qidi ships these printers
* Everything you need for input shaping and of course the touch screen functionality.
* no klippain-shaketune or other things. Simply a stock basis for everyone.

This makes it: <br/>
![image](https://github.com/user-attachments/assets/bf28afbb-8951-48b3-b1dd-7e5a17b6c321)
On a 8GB EMMC.

# Flashing klipper
We first need to install a mainline (untouched and official) klipper. <br>
The stock system from Qidi has a modified klipper that can be updated. <br>
This needs to be changed to be free to use the software we like. <br>
To archive this, the klipper on the host system (the "computer" of your printer) needs to get a new klipper version and all the subystems that have their own micro controllers needs a matching klipper firmware too. <br>
In this chapter we will focus on the mainboard: The host system, but also on the microcontroller (that controls the in- and outputs) which I call the mainboard MCU (micro controller unit). <br>


## Flashing the Mainboard MCU:
1. Format a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized microSD cards will work if you create a partition not larger then 32GB).
2. Go and find the latest precompiled klipper version here: <br>
https://github.com/Phil1988/FreeDi/tree/master/mainboard_and_toolhead_firmwares <br>
They are named „**X_4.bin**“ for the X3-series (X-Smart3, X-Plus3, X-Max3) and "**qd_mcu.bin**" for the Q1 Pro and Plus4.
3. Please click on the file names and download them as "**raw file**":<br>
![image](https://github.com/user-attachments/assets/933b3dca-dfe6-4a3d-9aee-694e8a4dcdcb)
4. Copy the „X_4.bin“ or "qd_mcu.bin" file to your microSD card.
5. Eject the microSD card from your computer.
6. Shut down your printer and wait at least 30sec.
7. Put the microSD card into the microSD card slot of the printers mainboard.
8. **You can now head to the next step "Flashing the operating system" to do both simultaniously (recommended)**

9. (Optional) Turn the printer on. The mainboard STM32F402 MCU will now be flashed (which takes about 10sec, but make sure to not turn it down before 1min… just in case).
10. (Optional) Turn off the printer and remove the microSD card if desired.<br> 
  You can verify that the firmware was successfully flashed, if the file on the microSD card has been renamed from **X_4.bin** to **X_4.CUR**.

# Flashing the operating system (OS) image:
### Preparation:
1. Simply download the image file for your needs.<br/>
You can find the full image at the [releases section](https://github.com/Phil1988/FreeDi/releases/).<br>
Search for a *.rar file, download it and unpack it (you will get an *.img file).<br>
2. Flash the *.img file to your EMMC card or an USB flash drive (eg. by using Win32DiskImager, balenaEtcher or a similar tool).
3. Insert the EMMC/USB drive to your printer.

### Mandatory side quest for Q1 Pro users:
Please prepare your toolhead before proceeding like in this guide:

### Mandatory side quest for Plus4 users:
Please prepare your toolhead before proceeding like in this guide:
https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Plus4)

### Turn the printer on:
1. Turn on the printer. It will boot the new operating system with all the software and configs I prepared.<br>
  Additionally (if this is the first start with the microSD inserted) the mainboard STM32F402 MCU will be flashed with the precompiled klipper I provided.<br/>
2. Done.<br/>

The whole operating system with the required software is now on your printer.<br>

# Flashing the display:

When the system boots, it will start my FreeDi software.<br>
This will detect your display model and its installed firmware.<br>
By doing so, it will identify that the firmware is not suitable and automatically flash my latest screen firmware that matches your display.<br>
This normally takes ~4min (which is a lot faster then the official 30-40min updates from Qidi).<br>
When finished, it will welcome you with an on-screen installation wizzard 🧙 <br>

![image](https://github.com/user-attachments/assets/c32959e1-8512-4843-a1e1-f94870a55719)


Note: It can happen that the flash process gets stuck. <br>
If you dont see the uploaded bytes conting up for more then 2 seconds, you can consider it as freezed.
This problem is known and is likely caused by a serial overload during the flash process. <br>
In this case, please simply switch off the printer and switch it on again. (It sometimes can need multiple attempts).


# Creating the "perfect match" with your hardware
Your operating system, mainboard MCU and screen are now set up.<br> 
Next, we need to ensure that the toolhead is running the same klipper version and adjust the configuration to match your specific hardware.<br>

Luckily, I put my buddy "wizzard" on to the system, which does a full on-screen setup.
It will guide you though these menues:
Select your language
Selecting the printer model
Installing the printer model - this will install the right klipper configs and macros I created for your printer
Setting the toolhead ID - this will look for your toolhead ID and insert it for you like magic ✨
Showing your ethernet IP address
Wifi connection display - all stock wifi modules being alreade preinstalled and work out of the box
Summerize your connection status and providing QR-Codes for quick access via your phone
Guiding you to flash the toolhead. X3-series will work fully automatically. 
Q1 Pro and Plus4 users will need to do one additional step - I'm sorry. It took days for me and some helpers, but there is really no other way to avoid this.


## Next:
For X3-series users (X-Smart3, X-Plus3, X-Max3)
For Q1 Pro users
For Plus4 users