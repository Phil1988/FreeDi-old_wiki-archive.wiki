> **Heads-up if you landed here via a direct link from another website/social media**   
> You're only seeing one chapter of the complete documentation.<br>
> Check out the full [installation guide](https://github.com/Phil1988/FreeDi/wiki/Introduction) to get the whole picture.

# Who's this guide for?<br/>

Anyone who owns a QIDI **X-Smart3** / **X-Plus3** / **X-Max3** / **Q1 Pro** / **Plus4** and wants to enjoy the magic of **FreeDi** ✨😊 <br>
**FreeDi v2.00 made installation easier than ever!**<br>
This is a beginners friendly step by step guide.<br>
Please grab a coffee and read it carefully 😉

---

# Installation Overview  

1. **Preparation**
2. Flashing the **mainboard MCU** (STM32F402)
3. Flashing the **Operating System** to the EMMC
4. First Boot → **Screen Flash**
5. Meet **the Wizard** to do the heavy lifting 🧙💪

---

# 1 - Preparation  

1. Go to the [releases section](https://github.com/Phil1988/FreeDi/releases) and download a full image.<br>
   The titles for those are declared with "(software and **image**)".<br>
   An example for a release with a full image attached is named like: **"FreeDi v2.00 (software and image)"**<br>
   Scroll down to the **Assets** and download the ***.rar archive** (For example `FreeDi_v2.00_25.02_6.6.65.rar`)<br>

2. Extract the *.rar archive.<br>
   You will receive the following files:<br>
      - a flashable OS *.img file for your EMMC<br>
      - a klipper MCU firmware file named `qd_mcu.bin`<br>
      - a klipper MCU firmware file named `X_4.bin`<br>

## What’s inside the pre-built image?  

| Component | Version (at time of writing) |
|-----------|-----------------------------|
| Armbian | Bookworm 25.02.0 (kernel 6.5.65) |
| FreeDi including a custom designed display firmware | v2.00 |
| Klipper | v0.13.0-154 |
| Moonraker | v0.9.3 |
| Mainsail | v2.14 |
| KIAUH | v6 |
| Crowsnest | v4.1.12 (stock camera profiles pre-installed) |
| Katapult & st-flash | latest |
| Extras | • custom created klipper configs for all supported printers <br> • all QIDI WiFi drivers <br> • ttyS2 fix, input-shaping deps, etc. |

No “klippain-shaketune” or other advanced extras - keepin it clean and lean.

### Footprint

After flashing, the OS uses **≈ 4.3 GB** of a 8 GB EMMC, leaving **~ 2.6 GB** free. <br> 
Have a 32 GB EMMC (Q1 Pro / Plus 4 or aftermarket)?<br>
Expand the file-system and enjoy **≈ 27.7 GB** head-room (see notes at the end for a "how-to").

For comparison: On my stock X-Max3 I had **~500 MB** left.

---

# 2 - Flashing the Mainboard MCU:
1. **Format a microSD ≤ 32 GB as FAT32** (maybe larger sized microSD cards will work if you create a partition not larger then 32GB).
2. **Copy** the correct `.bin` file to your microSD:
   - **X3 Series Users:** `X_4.bin`
   - **Q1 Pro and Plus4 Users:** `qd_mcu.bin`

> The confusing file names follow QIDI’s hardware conventions and are beyond my control.

3. Power **off** the printer and wait ~30s.  
4. **Remove the cover** on the backside of your printer (watch the fan cable). 
5. **Insert the microSD** into the microSD card slot of the mainboard . 
6. *Pro-tip:* Leave the card in and continue with the next step → **3 - Flashing the Operating System**   
7. (Optionally if you insist on flashing MCU-only) Power on → wait ~10s → power off → remove the microSD.   
   Successful flash = file renamed to `*.CUR`.


# 3 - Flashing the Operating System  

1. Make sure your printer is **off**.
2. Remove the EMMC from your printer.
3. Flash the *.img file you just extracted to your EMMC card (using Win32DiskImager, balenaEtcher or a similar tool).
4. Re-insert the EMMC drive to your printer.


## Mandatory “Side Quests” for **Q1 Pro and Plus4**
These printers need an extra minute of love **before** first boot:

| Model | What to do |
|-------|------------|
| **Q1 Pro** | [Prepare the toolhead](https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Q1-Pro)) |
| **Plus 4** | [Prepare the toolhead](https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Plus4)) |

## Power-up
Switch the printer **on**.<br>
The first boot will  
* flash the mainboard MCU (if microSD present),  
* boot the OS,  
* and launch klipper, FreeDi, etc..  

The whole operating system with all the required software is now on your printer ✨

---

# 4 - First Boot → Screen Flash  

When the system boots, it will start FreeDi.<br>
This will detect your display model and its installed firmware.<br>
By doing so, it will identify that the firmware is not suitable and automatically flash the latest screen firmware that matches your display.<br>
This normally takes about 2-4min (which is a waay faster then QIDIs 30-40min updates).<br>
When finished, it will welcome you like: <br>

![image](https://github.com/user-attachments/assets/c32959e1-8512-4843-a1e1-f94870a55719)

> [!NOTE]
> **Note: It can happen that the flash process gets stuck.**<br>
> If you dont see the uploaded bytes conting up for more then a few seconds, you can consider it as freezed.<br>
> This problem is known and is likely caused by a serial overload during the flash process.<br>
> In this case, please simply switch off the printer and switch it on again. (It sometimes can need multiple attempts)<br>

> [!NOTE]
> **After the display firmware is being installed, it can happen that the "boot bar" finishes, but nothing happens.**<br>
> The screen might be in a "blocked status" after flashing it.  <br>
> If that is the case, please power cycle.  

---

# Before you continue

It would be nice if you could consider giving this project a star on [github](https://github.com/Phil1988/FreeDi).<br>
Why? <br>
Because it ****helps others to find this project more easily**** and doesnt cost you a penny 😉<br>
<img width="966" height="366" alt="image" src="https://github.com/user-attachments/assets/7c89466b-d3f9-4b49-b161-a8fe38323098" />

---

# 5 - Meet the Wizard 🧙

The operating system, mainboard MCU and screen are now set up.<br> 
Next, we need to install and configure klipper, flashing the toolhead and more.

Luckily there is my buddy Wizard to do the heavy lifting for you.<br>
It will guide you through:
* Language selection
* Printer model selection
* Installing the printer model - this will install klipper configs/macros and more I created for your printer
* Setting the toolhead ID - this will look for your toolhead ID and insert it for you like magic ✨
* Showing your ethernet IP address if connected
* Wifi connection display - all stock wifi modules being already preinstalled and work out of the box
* Summerize your connection status and providing QR-Codes for quick access via your phone
* Guiding you to flash the toolhead with the katapult bootloader and klipper. 
  * For the X3-series it will work fully automatic. 
  * Q1 Pro and Plus4 users: Make sure you followed the "side quest" and the USB<->toolhead connection is prepared :) 

> The Wizard has already guided **100+ printers** safely. <br>
> If anything looks fishy (e.g., it claims you own a Q1 Pro but you’re staring at an X-Smart 3), **stop and ask the community**.<br>
> The cause is a hardware malfunction and proceeding will not heal anything for you 😅


## The Final Piece – Let the Wizard Cast Its Last Spell ✨

The on-screen **Wizard** takes care of (almost) everything: flashing klipper, dropping in the right config/macro/theme, writing your toolhead ID, and verifying network access, etc..  
It looks simple on the surface, but there's a ton of logic underneath and testing behind.<br>
You don't need a terminal or special skills, but please:

1. **Watch the prompts carefully.**  
   If anything feels off, **stop immediately and ping the community** - better safe than sorry.

2. **Special step for Q1 Pro & Plus 4 owners only** – **boot-mode required  **
   When it comes to toolhead flashing, the Wizard screen shows a QR code that links to an extra page, but people often miss it.  
   Please read the dedicated pages so that his spells succeeds:  
   • [Q1 Pro info page](https://github.com/Phil1988/FreeDi/wiki/Wizard-info-page:-Q1-Pro)  
   • [Plus 4 info page](https://github.com/Phil1988/FreeDi/wiki/Wizard-info-page:-Plus4)

3. **Let it finish, then power-cycle.**  
   When completed the Wizard and the installation, the screen will forward you to the main menue.<br>
   I recommend shutting the printer down via Settings (gear icon) → Advanced → Shutdown Printer (as you always should), <br>
   then turning the printer off, removing the micro-SD card, <br>
   and confirming that *.bin has automatically been renamed to *.CUR. <br>
   Re-attach the rear cover and - finito!<br>



---

### Enjoying FreeDi? ☕️❤️

Months of spare-time coding, testing, documentation and helping users with (not only FreeDi-) issues went into this project.<br>
If you liked the Wizard or FreeDi makes you love your printer more than ever 💖,<br>
please consider buying me a coffee to keep this project alive:<br>
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/B0B4V3TJ6)


---

## Next:
I recommend doing the "CALIBRATION" that you will find on the sidebar of this wiki. <br>
It shows you how you can level the bed, calibrate the z-offset and do all the important "one time only" tasks that you should do for the best print results and the best user experience.

Happy printing 😊