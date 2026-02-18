# FreeDi FAQ

## 📋 Table of Contents

### General Issues
- [Screen update gets stuck during firmware update](#screen-update-gets-stuck-during-firmware-update)
- [I updated, but something isn't working any more](#i-updated-but-something-isnt-working-any-more)
- [I have installed/updated something, and now FreeDi/the screen doesn't work](#i-have-installedupdated-something-and-now-freedithe-screen-doesnt-work)
- [How do I reinstall FreeDi?](#how-do-i-reinstall-freedi)

### Update Problems
- [I think I can't update to the latest version of FreeDi](#i-think-i-cant-update-to-the-latest-version-of-freedi)
- [I think I can't update to the latest version of klipper](#i-think-i-cant-update-to-the-latest-version-of-klipper)
- [I have installed additional software (shaketune, Spoolman, etc.) and FreeDi doesn't start since](#i-have-installed-additional-software-shaketune-spoolman-etc-and-freedi-doesnt-start-since)

### Hardware-Specific Issues
- [My toolhead is only visible when in boot mode](#my-toolhead-is-only-visible-when-in-boot-mode)

### Browser & Network Issues
- [Safari shows "connecting to..." and gets stuck (macOS/iOS)](#safari-shows-connecting-to-and-gets-stuck-macosios)

### Reverting to Stock
- [How to revert back to stock Qidi?](#how-to-revert-back-to-stock-qidi)

---

## General Issues

### Screen update gets stuck during firmware update

<details>
<summary><strong>Screen update gets stuck during firmware update</strong></summary>

It can occasionally happen that the flash process gets stuck.<br>
This problem is known and is caused by a serial overload during the flash process.<br>
In this case, please simply switch off the printer and switch it on again.<br>
FreeDi will detect the corrupted screen firmware and start to flash the firmware again.<br>
Sometimes it needs several attempts.

</details>

---

### I updated, but something isn't working any more

<details>
<summary><strong>I updated, but something isn't working any more</strong></summary>

When I release a new version, you will find them at the [release section](https://github.com/Phil1988/FreeDi/releases).<br>
Normally you will find important release information there such as update and install notes.<br>
Sometimes there will be even `announcements` at the issues section that additionally will pop up on your Mainsail notification bell.<br>
Check this first before you update - that's why I use announcements :)
<br><br>
In any case: Check if the additional information/instructions I gave solves your problem.<br>
If not, contact the community on discord or open an issue or a discussion here on git.

</details>

---

### I have installed/updated something, and now FreeDi/the screen doesn't work

<details>
<summary><strong>I have installed/updated something, and now FreeDi/the screen doesn't work</strong></summary>

If you see a log/debug message saying:
<br><br>
`Firmware update failed: SerialBase.read_until() got an unexpected keyword argument 'expected'`
<br><br>
It tells you that you installed an older version of pyserial.<br>
You must have at least v3.5 for FreeDi to work.<br>
To solve this, please install pyserial 3.5 (or higher) by doing this:
<br><br>

```bash
/home/mks/klippy-env/bin/python3 -m pip install pyserial==3.5
```

<br>
If you updated klipper, it will delete the klipper (-> klippy/extras) folder and break symlinks by that.<br>
On FreeDi v2.03 and later I included a auto-repair-mechanism for that.<br>
Everyone else can simply run the installation script to fix this:
<br><br>

```bash
cd ~/FreeDi && ./install.sh
```

</details>

---

### How do I reinstall FreeDi?

<details>
<summary><strong>How do I reinstall FreeDi?</strong></summary>

Simply run this command, to delete, download and install FreeDi again:
<br><br>

```bash
cd ~ && rm -rf FreeDi && git clone https://github.com/Phil1988/FreeDi ~/FreeDi && cd ~/FreeDi && ./install.sh
```

</details>

---

## Update Problems

### I think I can't update to the latest version of FreeDi

<details>
<summary><strong>I think I can't update to the latest version of FreeDi</strong></summary>

On some installations it can occasionally happen that your local git doesn't fetch the right tags or heads.<br>
For v2.00 if you see this:
<br><br>
![image](https://github.com/user-attachments/assets/48104547-a473-4640-9893-b309bbe7b5ea)
<br><br>
It means that you are still on v1.42.<br>
To check it yourself, you can go to the [commits](https://github.com/Phil1988/FreeDi/commits/master/) and check the number you are seeing.<br>
In the example the commit `30c9b57` is not the latest and was pre v2.00:
<br><br>
![image](https://github.com/user-attachments/assets/b64a8ec2-b6b1-49c0-a6c9-5e64af816966)
<br><br>
There is no such a thing as "do always this and it fixes it for you" and you need to check why it is not seeing the latest update by:
<br><br>

```bash
cd ~/FreeDi
git remote -v
git remote show origin
git config --get-all remote.origin.fetch
git rev-parse --abbrev-ref --symbolic-full-name @{u}
```

<br>
In most cases this will be enough to fetch the missing tags:
<br><br>

```bash
cd ~/FreeDi
git fetch --tags
```

<br>
Some don't see the branch refspec and need to add this:
<br><br>

```bash
cd ~/FreeDi
git config --add remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git config --add remote.origin.fetch "+refs/tags/*:refs/tags/*"
git fetch origin
```

</details>

---

### I think I can't update to the latest version of klipper

<details>
<summary><strong>I think I can't update to the latest version of klipper</strong></summary>


In some conditions it can happen that Moonraker Update Manager (that guy that you see on the Mainsail Machine tab) cant find the latest klipper version for updating.

There are 2 reasons:
1. The Update Manager only lists "stable" updates. If you really want to go to the latest "edge"/developer versions you can use the installed KIAUH, but **I do not recommend it**, as it often includes bugs.
2. Your local klipper git might be damaged (reasons can be various because git can be a rabbit hole).

To check that, ssh into your printer.<br>
The following commands help you to analyze the status.<br>
There is one "fixing way" at the end that resets your klipper repo - but it may be better to check and understand what is causing this first.<br>
For that please also get some help if you are not familiar with this.<br>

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

Caution!<br>
I do not recommend to do this blindly as it might be useful to understand first what is causing the issue on your local klipper repository.<br>
By this your will reset your local klipper and overwrite it with the latest remote version (mainline klipper from its official repository):

Switch the current branch to the main development branch:
```
git checkout master
```

Reset the current branch to exactly match the latest state of origin/master, discarding local changes:
```
git reset --hard origin/master
```

After doing so, your klipper should be clean and in sync with official klipper.<br>
To make your machine fully functional, you might need some extra modules that klipper doesnt include.<br>
As part of this project, I have created the necessary modules for the supported printer models.<br>
The easiest way to install them is via the install script.<br>
Start the install script and follow the instructions.<br>
You will need to answer a few questions about your setup or enter the sudo password (default “makerbase”):
```
cd ~/FreeDi && ./install.sh
```

</details>

---



### I have installed additional software (shaketune, Spoolman, etc.) and FreeDi doesn't start since

<details>
<summary><strong>I have installed additional software (shaketune, Spoolman, etc.) and FreeDi doesn't start since</strong></summary>

Some programs (especially shaketune) have been reported to cause problems.<br>
The reason is that FreeDi starts after Moonraker has been started, but other software cause moonraker to have a slower start or make it get "ready" at a later point.<br>
To overcome this, please increase the starting delay of FreeDi to make sure it starts when moonraker is really "ready".
<br><br>
Please do this:
<br><br>

```bash
sudo nano /etc/systemd/system/FreeDi.service
```

<br>
Change the delay to 15 at the following line:
<br><br>

```ini
ExecStartPre=/bin/sleep 15
```

<br>
Exit (CTRL+X), save the changes and reboot.

</details>

---

## Hardware-Specific Issues

### My toolhead is only visible when in boot mode

<details>
<summary><strong>My toolhead is only visible when in boot mode</strong></summary>

This affects about 0.5% of users with a RP2040 toolhead MCU.<br>
The standard clock seems to be too fast for them, that's why CLKDIV4 needed to be used on klipper v0.12 (on FreeDi v1.x).<br>
For some reason this doesn't even work any more on klipper 0.13.0-154.<br>
There is no higher divider selectable on the menuconfig pre-compiling, so I made a "special" version for those affected.
<br><br>

**For X3 series on FreeDi 2.00 only:**
<br><br>

```bash
# Put your toolhead in boot mode: Remove back cover, hold boot, click reset, release both

# stop klipper so the USB device is free
sudo systemctl stop klipper.service

# unmount if it happens to be mounted; message will show if not mounted
sudo umount /flash_mount
sudo umount /dev/sda1

# run lsblk and look for the UF2 drive with 128MB size (e.g. /dev/sda1)
lsblk -o NAME,SIZE,LABEL,MOUNTPOINT

# create mount point mount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
sudo mkdir -p /flash_mount
sudo mount /dev/sda1 /flash_mount

# check that the drive is readable
ls /flash_mount/INFO_UF2.TXT

# THE FIRST IMPORTANT STEP: erase the current_firmware
sudo cp ~/FreeDi/mainboard_and_toolhead_firmwares/v0.13.0-154/flash_nuke.uf2 /flash_mount

# create mount point mount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
sudo mkdir -p /flash_mount
sudo mount /dev/sda1 /flash_mount

# check that the drive is readable
ls /flash_mount/INFO_UF2.TXT

# THE SECOND IMPORTANT STEP: write my special klipper version:
sudo cp ~/FreeDi/mainboard_and_toolhead_firmwares/v0.13.0-154/Toolhead_X3.uf2 /flash_mount

# unmount if it happens to be mounted; message will show if not mounted
sudo umount /flash_mount
sudo umount /dev/sda1
```

<br>

**For Q1 Pro only:**
<br><br>
Please download these attached zip files and unpack it and upload the *.uf2 firmwares to your `/home/mks/` folder:
<br><br>
[flash_nuke.zip](https://github.com/user-attachments/files/21052187/flash_nuke.zip)<br>
[SPECIAL_klipper_v0.13.0-154.zip](https://github.com/user-attachments/files/21052192/SPECIAL_klipper_v0.13.0-154.zip)
<br><br>
Then please do this:
<br><br>

```bash
# Put your toolhead in boot mode: Remove back cover, hold boot, click reset, release both

# stop klipper so the USB device is free
sudo systemctl stop klipper.service

# unmount if it happens to be mounted; message will show if not mounted
sudo umount /flash_mount
sudo umount /dev/sda1

# run lsblk and look for the UF2 drive with 128MB size (e.g. /dev/sda1)
lsblk -o NAME,SIZE,LABEL,MOUNTPOINT

# create mount point mount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
sudo mkdir -p /flash_mount
sudo mount /dev/sda1 /flash_mount

# check that the drive is readable
ls /flash_mount/INFO_UF2.TXT

# THE FIRST IMPORTANT STEP: erase the current_firmware
sudo cp ~/flash_nuke.uf2 /flash_mount

# create mount point mount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
sudo mkdir -p /flash_mount
sudo mount /dev/sda1 /flash_mount

# check that the drive is readable
ls /flash_mount/INFO_UF2.TXT

# THE SECOND IMPORTANT STEP: write my special klipper version:
sudo cp ~/SPECIAL_klipper_v0.13.0-154.uf2 /flash_mount

# unmount if it happens to be mounted; message will show if not mounted
sudo umount /flash_mount
sudo umount /dev/sda1
```

</details>

---

## Browser & Network Issues

### Safari shows "connecting to..." and gets stuck (macOS/iOS)

<details>
<summary><strong>Safari shows "connecting to..." and gets stuck (macOS/iOS)</strong></summary>

**Problem:**<br>
Safari on macOS 26.3 (Tahoe) and iOS 26.2 has known bugs with HTTP WebSocket connections. Users see "connecting to XXX.XXX.XXX.XXX" and need to use Cmd+Option+R (force reload) every time to access Mainsail.
<br><br>

**Root Cause:**<br>
Safari sends incorrect CONNECT requests instead of proper WebSocket upgrade requests when using HTTP. HTTPS resolves this issue.
<br><br>

**Quick Workaround (not recommended):**<br>
Continue using HTTP and press Cmd+Option+R every time you reload the page in Safari.
<br><br>

---

#### Choose Your Solution:

**Option 1: Quick Fix (HTTPS only - Port 443)**<br>
✅ **Pros:** Simple one-file replacement, no browser warnings<br>
❌ **Cons:** Only works on port 443, users must type `https://` manually, must update slicer connection settings
<br><br>

**Option 2: Complete Solution (HTTP + HTTPS redirect) - Recommended**<br>
✅ **Pros:** Users can still type `http://` (auto-redirects to HTTPS), works on both ports 80 and 443, no slicer changes needed<br>
❌ **Cons:** All browsers show a one-time security warning due to self-signed certificate (click "Advanced" → "Continue")
<br><br>

---

#### Option 1: Quick Fix - HTTPS Only (Port 443)

**Download the file:**<br>
[mainsail.zip](https://github.com/user-attachments/files/25160655/mainsail.zip)
<br><br>

**Installation:**

1. Upload the `mainsail` file to your home directory (`~/`) using WinSCP or similar tool
2. Connect via SSH and run:
<br><br>

```bash
# Backup your current config
sudo cp /etc/nginx/sites-available/mainsail /etc/nginx/sites-available/mainsail.backup

# Replace with new config
sudo cp ~/mainsail /etc/nginx/sites-available/mainsail
sudo chown root:root /etc/nginx/sites-available/mainsail
sudo chmod 644 /etc/nginx/sites-available/mainsail

# Test and reload nginx
sudo nginx -t
sudo systemctl reload nginx
```

<br>

**Important:** Users must now access Mainsail via `https://XXX.XXX.XXX.XXX` instead of `http://XXX.XXX.XXX.XXX`. Update your slicer connection settings accordingly.
<br><br>

**To restore if needed:**
<br><br>

```bash
sudo cp /etc/nginx/sites-available/mainsail.backup /etc/nginx/sites-available/mainsail
sudo systemctl reload nginx
```

---

#### Option 2: Complete Solution - Enable HTTPS with HTTP redirect (Recommended)

This solution enables HTTPS with automatic HTTP-to-HTTPS redirect, so users can still type `http://XXX.XXX.XXX.XXX` and will be automatically redirected to the secure connection. No slicer configuration changes needed.
<br><br>

**Trade-off:** All browsers (Safari, Chrome, Firefox, Edge) will show a "Your connection is not private" security warning on **first visit only** because we use a self-signed certificate. Users click "Advanced" → "Continue" once, then everything works normally. This one-time warning affects all users equally, whereas the HTTP-only approach permanently breaks Safari.
<br><br>

**Why the warning?**<br>
The self-signed certificate warning is unavoidable without a trusted CA-signed certificate, which requires a public domain (not feasible for local IP addresses).
<br><br>

**Download the files:**<br>
[Safari_fix.zip](https://github.com/user-attachments/files/25160647/Safari_fix.zip)
<br><br>
Contains:<br>
- `mainsail` - nginx configuration<br>
- `nginx-selfsigned.crt` - SSL certificate (10 year validity)<br>
- `nginx-selfsigned.key` - SSL private key
<br><br>

**Installation:**

1. Upload all three files to your home directory (`~/`) using WinSCP or similar tool
2. Connect via SSH and run:
<br><br>

```bash
# Backup your current config
sudo cp /etc/nginx/sites-available/mainsail /etc/nginx/sites-available/mainsail.backup

# Copy Mainsail config
sudo cp ~/mainsail /etc/nginx/sites-available/mainsail
sudo chown root:root /etc/nginx/sites-available/mainsail
sudo chmod 644 /etc/nginx/sites-available/mainsail

# Copy SSL Key
sudo cp ~/nginx-selfsigned.key /etc/ssl/private/nginx-selfsigned.key
sudo chown root:root /etc/ssl/private/nginx-selfsigned.key
sudo chmod 600 /etc/ssl/private/nginx-selfsigned.key

# Copy SSL Certificate
sudo cp ~/nginx-selfsigned.crt /etc/ssl/certs/nginx-selfsigned.crt
sudo chown root:root /etc/ssl/certs/nginx-selfsigned.crt
sudo chmod 644 /etc/ssl/certs/nginx-selfsigned.crt

# Test and reload nginx
sudo nginx -t
sudo systemctl reload nginx
```

<br>

**Test in browser:**<br>
Open `http://XXX.XXX.XXX.XXX` (your printer IP) in any browser. You'll be automatically redirected to `https://` and see a security warning on first visit. Click "Show Details" / "Advanced" → "Visit this website" / "Continue". The Safari WebSocket problem is now fixed!
<br><br>

**To restore if needed:**
<br><br>

```bash
sudo cp /etc/nginx/sites-available/mainsail.backup /etc/nginx/sites-available/mainsail
sudo systemctl reload nginx
```

</details>

---

## Reverting to Stock

### How to revert back to stock Qidi?

<details>
<summary><strong>How to revert back to stock Qidi?</strong></summary>

You will need to flash 4 systems:<br>
- the screen<br>
- the toolhead<br>
- the mainboard mcu<br>
- the mainboard host (that runs klipper like a raspberry pi)
<br><br>
The tricky part is the screen firmware as there is no way (that I know) to flash it via serial.<br>
X3 series owners can flash it with a microSD card but Q1 Pro and Plus4 users have to disassemble the screen for this - very inconvenient.<br>
So I recommend using my "pipeline" to flash the screen while still using FreeDi.
<br><br>

**Collect all needed Files:**<br>
- screen firmware (for the screen)<br>
- X3 series: X_4.bin (for the mainboard MCU)<br>
- Q1 Pro and Plus4: qd_mcu.bin (for the mainboard MCU)<br>
- toolhead firmware (for the toolhead)<br>
- Stock EMMC OS *.img file (for the host system)
<br><br>

You can find the screen firmwares (ending with *.tft) in `~/FreeDi/screen_firmwares/`.<br>
Note the file name of the FreeDi screen firmware for your printer.<br>
Rename the FreeDi screen firmware for your printer to something else.<br>
Copy Qidi screen firmware to `~/FreeDi/screen_firmwares/`.<br>
Rename it to the filename you noted before.
<br><br>

Stop the FreeDi service and start it manually to force it flashing the screen with the stock firmware:
<br><br>

```bash
sudo systemctl stop FreeDi.service
cd ~/FreeDi/FreeDiLCD && sudo ~/klippy-env/bin/python3 start.py -debug -force_flash
```

<br>
Flash toolhead with the QIDI firmware.<br>
Flash mainboard MCU the QIDI firmware (using a microSD).<br>
Flash the stock QIDI OS to your EMMC.

</details>
