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

# Flashing a klipper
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
1. Simply download the image file for your needs.<br/>
You can find the full image at the [releases section](https://github.com/Phil1988/FreeDi/releases/).<br>
Search for a *.rar file, download it and unpack it (you will get an *.img file).<br>
2. Flash the *.img file to your EMMC card or an USB flash drive (eg. by using Win32DiskImager, balenaEtcher or a similar tool).
3. Insert the EMMC/USB drive to your printer.
4. Turn on the printer. It will boot the new operating system with all the software and configs I prepared.<br>
  Additionally (if this is the first start with the microSD inserted) the mainboard STM32F402 MCU will be flashed with the precompiled klipper I provided.<br/>
4. Done.<br/>

The whole operating system with the required software is now on your printer.<br>

# Flashing the display:

When the system boots, it will start my FreeDi software.<br>
It will detect your display model and its installed firmware.<br>
By doing so, it will identify that the firmware is not suitable and automatically flash my latest screen firmware to the screen.<br>
This normally takes ~4min (which is a lot faster then the official 30-40min updates from Qidi).<br>
When finished, it will welcome you with an on-screen installation wizzard 🧙 <br>

Note: It can happen that the flash process gets stuck. <br>
This problem is known and is likely caused by a serial overload during the flash process. <br>
In this case, please simply switch off the printer and switch it on again. (It sometimes can need multiple attempts).









# Creating the "perfect match" with your hardware
Your operating system and screen are now set up.<br> 
Next, we need to ensure that the subsystems (mainboard MCU and toolhead) are running the same Klipper version and adjust the configuration to match your specific hardware.<br>

Open the Mainsail UI of your printer with a browser by entering the printer's IP address.<br>
Don't use the modified port (10088) that you might know from the stock machine. <br>
Then go to the "MACHINE" section:<br>
![image](https://github.com/user-attachments/assets/52c259ee-a369-45b1-b959-2c339ed4745f)

If everything is working correctly, you will find a box on the right side.
This will show your current Klipper versions for the MCU, the toolhead (MKS_THR) and also the host:<br>
![image](https://github.com/user-attachments/assets/9c06bb24-65bb-4696-80a1-1fc8a62d9206)

Dont worry if you cant see it yet.<br>
This is normal if your config is not completely correct.<br>
You can fix it by following this guide :)<br>


You may also see a hint, that your printer cant find the toolhead (MKS_THR):<br>
![image](https://github.com/user-attachments/assets/95cd08c0-0ed1-43ae-9b1a-a91b01af4855)
<br>
Dont worry, that is completely OK!<br>
It simply says it cant find your toolhead by the default ID I set as placeholder.<br>
We will fix this in soon, but before we do that, please...<br>

### Adjust the printer configuration to your specific hardware

As you have [read](https://github.com/Phil1988/FreeDi/wiki/Why-creating-a-backup-is-important), Qidi bought several different hardware revisions of their printers.<br>
Open the printer.cfg and compare it to your [backup](https://github.com/Phil1988/FreeDi/wiki/Creating-backups) version. <br>
It might be missing some entries (e.g. it may not include the controllable board fan if your printer support that - mistyped in the Qidi config as borad_fan) or it has different values for the run_current for your steppers.<br>
<br>
Please make sure to not overlook the [post install and config section](https://github.com/Phil1988/FreeDi/wiki/Post-install-and-config-section) where I try to collect and share the different sections.<br>
Take your time here.<br>
<br>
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
<br>

## #2 Your mainboard MCU and the toolhead are NOT on Klipper v0.12.0-289 <br>- and you want it the easy way?
<details>
  <summary>Yes please, go easy on me!</summary>
<br>


## On FreeDi v1.40 and later
<details>
  <summary>Yes I am using FreeDi v1.40 or later</summary>
<br>

### Flashing the toolhead and MCU automatically using klipper auto flasher (KAF)

If you are using FreeDi v1.40 and higher, you can use the new "klipper auto flasher" tool.
To use it you simply have to do the following:
1. **Shut off the printer.**
2. **Open the back cover of your toolhead.**
3. **Press and hold the boot button.**
   Here is an example image to help you locate the buttons:

   ![image](https://github.com/user-attachments/assets/54ba313f-4130-4fbf-a552-40561913d158)<br>
   It might look different for your toolhead, as different revisions have been installed in the machines.

4. **Switch the printer on and then release the boot button.**<br>
   The toolhead is now starting in boot mode.<br>
   **FreeDi will automatically recognize the toolhead and flash the latest klipper to it**.<br>
   When finished, **FreeDi will flash klipper to MCU on your mainboard too**.<br>
   **Magic made simple** 🧙✨

You only have to enter the serial ID to your config..

### Enter the serial ID to your printer.cfg
1. SSH to your printer (eg. via putty) and run the command <br>
`ls /dev/serial/by-id/*`
Note the device ID which will be printed like:<br>
![image](https://github.com/user-attachments/assets/812de1cf-eec4-444e-b009-eb58c3d10a97)

2. Connect to your printer via your favorite browser and replace the ID in the [mcu MKS_THR] section of the printer.cfg with the one you got before:<br>
![image](https://github.com/user-attachments/assets/8d7d9c47-9518-4ab0-b9b7-e03b3edfaa87)

3. Dont forget to hit save & restart at the top right corner ;)
<br/>
</details>

## On FreeDi lower than v1.40
<details>
  <summary>Yes I am using FreeDi v1.30 or older</summary>
To make it easy for you, I pre-compiled files for your subsystems.<br>
You can find them in the  

[mainboard_and_toolhead_firmwares section](https://github.com/Phil1988/FreeDi/tree/master/mainboard_and_toolhead_firmwares/v0.12.0-289).<br>
Make sure you get the version matching your Klipper.<br>

You will see a Toolhead_RP2040.uf2 for the toolhead and a X_4.bin for the mainboard MCU:<br>
![image](https://github.com/user-attachments/assets/20176cb6-4e01-4af9-99d2-60b75683827a)
<br>
Please klick on the file names and download them as "raw file":<br>
![image](https://github.com/user-attachments/assets/933b3dca-dfe6-4a3d-9aee-694e8a4dcdcb)
<br/>
Use a sftp client (eg. WinSCP) and uploaad the Toolhead_RP2040.uf2 to ~/FreeDi.<br>
Save the X_4.bin somewhere on your computer. You will need it in the next step to flash the mcu.


## Flashing the Mainboard MCU:
1. Format a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized SD-cards will work if you create a partition not larger then 32GB).
2. Copy the „X_4.bin“ file to this SD-card.
3. Eject the microSD card from your computer.
4. Shut down your printer and wait at least 30sec.
5. Put the microSD card into the SD card slot of the printers mainboard.
6. Turn the printer on. The mainboard STM32F402 MCU will now be flashed (which takes about 10sec, but make sure to not turn it down before 1min… just in case).
7. (Optional) Turn off the printer and remove the SD card if desired.<br> 
  You can verify that the firmware was successfully flashed, if the file on the SD card has been renamed from **X_4.bin** to **X_4.CUR**.

## Flashing the THR toolhead:<br/>

### Put your Toolhead into "RP2 Boot" mode.
1. Remove the back cover of the tool head.<br/>
2. Press and hold the „boot“ button.<br/>
  Here is an example image to help you locate the buttons:

  ![image](https://github.com/user-attachments/assets/54ba313f-4130-4fbf-a552-40561913d158)<br>
  It might look different for your toolhead, as different revisions have been installed in the machines.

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

Run lsblk:

````
lsblk
````

See if you can find a partition at **128MB size**.
This means it is in boot mode and the partition is "sda1":<br/>
![Image](https://github.com/user-attachments/assets/fdf21531-30a4-487f-9cc9-8c6b5d8eedbb)
<br/>
This means it NOT in boot mode:<br/>
![tut2 8](https://github.com/user-attachments/assets/20a19fd9-cfd4-40c9-8d9d-e7ee38d802a6)<br/>
if thats the case, go back to step 1.<br/><br/>

### Flashing the firmware to the toolhead.<br/>
5. Find the file Toolhead_RP2040.uf2 from the [mainboard_and_toolhead_firmwares section](https://github.com/Phil1988/FreeDi/tree/master/mainboard_and_toolhead_firmwares/v0.12.0-289) matching your Klipper version.<br/>
6. Download it.<br/>
7. Use your favourite program to copy this file to the ~/FreeDi folder of your printer (eg. WinSCP).<br/>
8. Flash the toolhead by run:<br/>

````
sudo cp ~/FreeDi/Toolhead_RP2040.uf2 /dev/sda1
````
9. Shut the system down (sudo shutdown) **and shut it off** (switch off or cable disconnected).<br/>
10. Wait a few seconds (at least ~10s) and turn the printer on.<br/>
<br>

### Enter the serial ID to your printer.cfg
11. SSH to your printer (eg. via putty) and run the command <br>
`ls /dev/serial/by-id/*`
Note the device ID which will be printed like:<br>
![image](https://github.com/user-attachments/assets/812de1cf-eec4-444e-b009-eb58c3d10a97)

12. Connect to your printer via your favorite browser and replace the ID in the [mcu MKS_THR] section of the printer.cfg with the one you got before:<br>
![image](https://github.com/user-attachments/assets/8d7d9c47-9518-4ab0-b9b7-e03b3edfaa87)

13. Dont forget to hit save & restart at the top right corner ;)
<br/>

</details>
</details>

<br>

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
| Klipper Version    | Screenshot |
|--------------------|------------|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/6cb80ed7-7735-4889-8396-c70b4c294c5f) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/4a97de22-1745-4921-95bc-3c7fa7f59d31) |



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

| Klipper Version    | Screenshot |
|--------------------|------------|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/142b1897-958f-4ccd-9d8c-c791de0ca6e2) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/c84736c7-e001-47bc-b39e-da6f12cd0d03) |

<br/>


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

</details>

