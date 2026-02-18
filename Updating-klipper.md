# MCU Firmware Update Guide (After Klipper Updates)

This guide explains how to update the firmware on your printer’s microcontrollers after a Klipper update: the **mainboard MCU** and the **toolhead MCU**. <br>
After some Klipper updates, the communication protocol between host and MCU changes, and older MCU firmware can become incompatible, which triggers errors in Mainsail until you reflash the affected MCU(s). 

Updating Klipper itself follows the usual, well-documented Klipper workflow and is not something special or “FreeDi-specific”. <br>
However, since this project is also aimed at beginners (and because it’s simply nice to have the *right* settings for your exact printer model at hand), I decided to provide this page as a practical step-by-step reference for everyone. <br>
My hope is that it helps you quickly confirm your model-specific `menuconfig` options and get back to printing with less guesswork.

> [!NOTE]
> If everything works and you don’t miss features, you can absolutely stay on your current version. <br>
> But if you updated Klipper and now see MCU mismatch/protocol errors, this page is the “get back to printing” checklist.

---

## When do I need this?

Typical symptoms in **Mainsail** (Console / Klipper errors) are messages like **“MCU Protocol error”** and hints that this is frequently caused by running older firmware on the MCU(s), recommending recompiling and reflashing.  
This can happen right after Klipper updates, even if your printer was perfectly fine before. 

> [!IMPORTANT]
> Don’t panic. These errors are fixable by updating the firmware on the listed MCU(s). 
 
> [!NOTE]
> If you’re unsure whether it’s the mainboard or toolhead that needs an update: Mainsail usually tells you which MCU(s) should be updated.

---

## Mainboard MCU (all models)

For all supported models, the **mainboard** firmware update workflow is the same:
1. Compile Klipper for the mainboard (`make menuconfig`, then build).
2. Copy the resulting `klipper.bin` to your PC.
3. Rename it to the printer-specific filename and flash it using the “easy” method you already know for your printer.

### 1) Compile the mainboard firmware

Run:

```bash
cd ~/klipper
make menuconfig
```

Now set the options to match the reference screenshots (double-check the Klipper version string shown in your system). <br>

> [!CAUTION]
> The screenshot show a baudrate of `250000` - this is obsolete. <br>
> Please make sure to set it to `500000` as this is the latest baud rate to avoid "timer too close" issues.

| Klipper Version | Screenshot |
|---|---|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/142b1897-958f-4ccd-9d8c-c791de0ca6e2) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/c84736c7-e001-47bc-b39e-da6f12cd0d03) |

Save and exit with `q`. <br>

### 2) Build the firmware

Run:

```bash
make clean
make -j4
```

This will generate a **klipper.bin** in: `/home/mks/klipper/out/` <br>

### 3) Copy, rename, and flash the mainboard firmware

You now have the compiled firmware file here: `~/klipper/out/klipper.bin` <br>
In step 3 you will do two things in order: **(3.1) rename** the file to the exact filename your mainboard expects, and **(3.2) flash** it using either microSD or SPI.

<br>

#### 3.1) Rename the firmware file (required)

Your mainboard will only recognize the update if the file has the correct name. <br>
Create a renamed copy in the same folder:

- `X_4.bin` for **X-Smart3**, **X-Plus3**, **X-Max3** <br>
Example (X-Smart3 / X-Plus3 / X-Max3):
```bash
cp ~/klipper/out/klipper.bin ~/klipper/out/X_4.bin
```

- `qd_mcu.bin` for **Q1 Pro**, **Plus4** <br>
Example (Q1 Pro / Plus4):
```bash
cp ~/klipper/out/klipper.bin ~/klipper/out/qd_mcu.bin
```

> [!TIP]
> I recommend using `cp` (as shown) instead of `mv`, so you keep the original `klipper.bin` as a fallback.

<br>

#### 3.2) Flash the mainboard firmware (choose one way)

You have **two** valid ways to flash the mainboard. Pick **A** or **B**.

---

##### Way A (classic): Flash via microSD (like first installation)

1. Copy the renamed file (`X_4.bin` or `qd_mcu.bin`) to a microSD card.
2. Power off the printer.
3. Insert the microSD card into the **mainboard microSD slot**.
4. Power on the printer and wait about **~10 seconds**.
5. Power off again.

> [!TIP]
> Recommendation: shut down the printer properly and then power it off (instead of hard cutting power), to reduce the chance of filesystem issues.

Remove the SD card afterwards and boot normally.

---

##### Way B (no SD handling): Flash via SPI using Klipper’s `flash-sdcard.sh`

If your microSD card is **already/still inserted in the mainboard**, you can flash over **SPI** using Klipper’s built-in script. <br>
This is based on Klipper’s SD-card update workflow, using `flash-sdcard.sh`.

Thanks to the awesome integration work by **[Ben](https://github.com/benlye)**: <br>
- https://github.com/Klipper3d/klipper/pull/6979 <br>
…and the follow-up work (which I integrated for older printers): <br>
- https://github.com/Klipper3d/klipper/pull/7006

**Important:** Use the script from your Klipper folder: `~/klipper/scripts/flash-sdcard.sh` (not a random copy).

###### X-Smart3 / X-Plus3 / X-Max3

Run (uses the renamed file from step 3.1):

```bash
~/klipper/scripts/flash-sdcard.sh -f ~/klipper/out/X_4.bin -b 500000 /dev/ttyS0 qidi-x-max3
```

> [!NOTE]
> The last parameter is `qidi-x-max3` here. There are also `qidi-x-smart3` and `qidi-x-plus3`, but it doesn’t matter which one you use because the mainboards/functions are identical.

###### Q1 Pro / Plus4

Run (uses the renamed file from step 3.1):

```bash
~/klipper/scripts/flash-sdcard.sh -f ~/klipper/out/qd_mcu.bin /dev/ttyS0 qidi-q1-pro
```

> [!NOTE]
> The last parameter is `qidi-q1-pro` here. There is also `qidi-plus4`, but it doesn’t matter which one you use because the mainboards/functions are identical.

---




## Toolhead MCU (model-specific)

This part depends on your printer model. Pick your device below (each section is linkable via its heading).

---

### X-Series (X-Smart3 / X-Plus3 / X-Max3)

<details>
<summary><strong>Toolhead MCU update (X-Series / RP2040 / UF2)</strong></summary>

<br>

#### Compile the toolhead firmware

Run:

```bash
cd ~/klipper
make menuconfig
```

Set it according to the screenshots below (match your Klipper version): <br>

| Klipper Version | Screenshot |
|---|---|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/6cb80ed7-7735-4889-8396-c70b4c294c5f) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/4a97de22-1745-4921-95bc-3c7fa7f59d31) |

Save and exit with `q`. <br><br>

Run:

```bash
make clean
make -j4
```

This generates a `klipper.uf2` file in `~/klipper/out/`.

<br>

#### Flashing the toolhead (RP2 Boot mode)

Bring the toolhead into **“RP2 Boot”** mode (see the “easy” section / your printer docs for how to enter it). <br>
Then check which partition appeared:

```bash
lsblk
```

In my example it shows up as `sda1`. Adjust the command to whatever you see and run:

```bash
sudo cp ~/klipper/out/klipper.uf2 /dev/sda1
```

After the copy finishes, reboot/power-cycle the printer so the toolhead restarts into Klipper firmware.

<br>
</details>

---

### Q1 Pro

<details>
<summary><strong>Toolhead MCU update (Q1 Pro / Katapult)</strong></summary>

<br>

Good news: since Katapult was installed during the FreeDi setup, you can update the toolhead without using the USB breakout cable again. <br>
Yes — that whole “extra wiring / breakout” step is gone now, and I’m honestly happy about it too.

#### Build Klipper for the Q1 toolhead

Run:

```bash
cd ~/klipper
make menuconfig
```

Set it like in this reference (example): <br>

Klipper 0.13.0-110<br>
![image](https://github.com/user-attachments/assets/48816fe1-8a51-4d85-85d6-8ce2da28635c)

Then build:

```bash
make clean
make -j4
```

<br>

#### Flash via Katapult (no breakout needed)

Stop Klipper first:

```bash
sudo systemctl stop klipper
```

Flash (choose **one** option):

```bash
python3 ~/katapult/scripts/flashtool.py -d /dev/ttyS2 -f ~/klipper/out/klipper.bin
```

or, if you want to flash a known-good prebuilt file:

```bash
python3 ~/katapult/scripts/flashtool.py -d /dev/ttyS2 -f ~/FreeDi/mainboard_and_toolhead_firmwares/v0.12.0-289/Toolhead_Q1_klipper.bin
```

> **Note:** Katapult’s `flashtool.py` workflow can command devices into the bootloader and then flash Klipper.

Restart Klipper:

```bash
sudo systemctl start klipper
```

<br>
</details>

---

### Plus4

<details>
<summary><strong>Toolhead MCU update (Plus4 / Katapult)</strong></summary>

<br>

Even better: with Katapult in place, you can update the toolhead without using an ST-Link V2 again. <br>
Yay — one less “advanced hardware tool” step in your life.

#### Build Klipper for the Plus4 toolhead

Run:

```bash
cd ~/klipper
make menuconfig
```

Reference screenshots (examples): <br>

![image](https://github.com/user-attachments/assets/70ae5dd5-d04b-46df-910b-2a801232439a)

Klipper 0.13.0-110<br>
![image](https://github.com/user-attachments/assets/0754dd9d-2a3e-49cd-ba3a-8f894565d2a1)

Then build:

```bash
make clean
make -j4
```

<br>

#### Flash via Katapult

Put the toolhead into Katapult bootloader mode: **double tap the reset button** to request Katapult to enter bootloader mode. <br>
Then run (choose **one** option):

```bash
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -b 500000 -d /dev/ttyS2 -f ~/klipper/out/klipper.bin
```

or, flashing a known-good prebuilt:

```bash
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -b 500000 -d /dev/ttyS2 -f ~/FreeDi/mainboard_and_toolhead_firmwares/v0.12.0-289/Toolhead_Plus4_klipper.bin
```

> **Note:** Katapult’s `flashtool.py` workflow can command devices into the bootloader and then flash Klipper.

Restart Klipper afterwards:

```bash
sudo service klipper start
```

<br>
</details>

---

## Klipper cant update

In some conditions it can happen that Moonraker Update Manager (that guy that you see on the Mainsail Machine tab) cant find the latest klipper version for updating.

There are 2 reasons:
1. The Update Manager only lists "stable" updates. If you really want to go to the latest "edge"/developer versions you can use the installed KIAUH, but **I do not recommend it**, as it often includes bugs.
2. Your local klipper git might be damaged (reasons can be various because git can be a rabbit hole).

To check that, ssh into your printer.
The following commands help you to analyze the status.
There is one "fixing way" at the end that resets your klipper repo - but it may be better to check and understand what is causing this first.
For that please also get some help if you are not familiar with this.

Change to the klipper dir:
```
cd ~/klipper
```

Check the current git status (branch, staged files, local changes):
```
git status

```

Show which remote repositories are configured and their URLs:
```
git remote -v
```

Show a short history of the latest commits with branch and tag decorations:
```
git log --oneline --decorate -n 5
```

Show the current commit, nearest tag, and whether there are local modifications:
```
git describe --always --tags --long --dirty
```

Download new commits, branches, and tags from the remote named “origin” without merging them:
```
git fetch origin
```

List references (branches/tags) available on the remote “origin” to verify connectivity:
```
git ls-remote origin
```


### Fixing the local klipper repo

Caution!
I do not recommend to do this blindly as it might be useful to understand first what is causing the issue on your local klipper repository.
By this your will reset your local klipper and overwrite it with the latest remote version (mainline klipper from its official repository):

Switch the current branch to the main development branch:
git checkout master
Reset the current branch to exactly match the latest state of origin/master, discarding local changes:
git reset --hard origin/master





---

## Troubleshooting tips

- If the error persists after flashing: reboot the printer once, then re-check Mainsail for which MCU(s) it still lists as incompatible.
- If you’re stuck in a loop after a major Klipper update: it’s usually because **one** MCU was updated but another one is still on an older firmware (mainboard + toolhead need to match the host expectations). 
- If you want a sanity-check: compare your `make menuconfig` screen with the reference screenshots for your version and model, then rebuild and flash again.

If something looks weird: grab a screenshot of the exact Mainsail error and ping me/community - we'll get you back to printing ☺️