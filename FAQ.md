# FreeDi FAQ

## Table of Contents

### General Issues
- [Screen update gets stuck during firmware update](#screen_stuck)
- [I updated, but something isn't working any more](#update_issues)
- [I have installed/updated something, and now FreeDi/the screen doesn't work](#broken_after_update)
- [How do I reinstall FreeDi?](#reinstall)

### Update Problems
- [I think I can't update to the latest commit](#update_fetch)
- [I have installed additional software (shaketune, Spoolman, etc.) and FreeDi doesn't start since](#software_conflicts)

### Hardware-Specific Issues
- [My toolhead is only visible when in boot mode](#toolhead_boot_only)

### Browser & Network Issues
- [Safari shows "connecting to..." and gets stuck (macOS/iOS)](#safari_websocket)
- [How to enable HTTPS to fix Safari connection issues](#https_setup)

### Reverting to Stock
- [How to revert back to stock Qidi?](#revert_stock)

---

## General Issues

<details id="screen_stuck">
  <summary>Screen update gets stuck during firmware update</summary>
<br>
It can occasionally happen that the flash process gets stuck.<br>
This problem is known and is caused by a serial overload during the flash process.<br>
In this case, please simply switch off the printer and switch it on again.<br>
FreeDi will detect the corrupted screen firmware and start to flash the firmware again.<br>
Sometimes it needs several attempts.
</details>

<details id="update_issues">
  <summary>I updated, but something isn't working any more</summary>
<br>
When I release a new version, you will find them at the [release section](https://github.com/Phil1988/FreeDi/releases).<br>
Normally you will find important release information there such as update and install notes.<br>
Sometimes there will be even `announcements` at the issues section that additionally will pop up on your Mainsail notification bell.<br>
Check this first before you update - that's why I use announcements :)
<br><br>
In any case: Check if the additional information/instructions I gave solves your problem.<br>
If not, contact the community on discord or open an issue or a discussion here on git.
</details>

<details id="broken_after_update">
  <summary>I have installed/updated something, and now FreeDi/the screen doesn't work</summary>
<br>
If you see a log/debug message saying:<br>
<br>
`Firmware update failed: SerialBase.read_until() got an unexpected keyword argument 'expected'`
<br><br>
It tells you that you installed an older version of pyserial.<br>
You must have at least v3.5 for FreeDi to work.<br>
To solve this, please install pyserial 3.5 (or higher) by doing this:

```bash
/home/mks/klippy-env/bin/python3 -m pip install pyserial==3.5
```

<br>
If you updated klipper, it will delete the klipper (-> klippy/extras) folder and break symlinks by that.<br>
On FreeDi v2.03 and later I included a auto-repair-mechanism for that.<br>
Everyone else can simply run the installation script to fix this:

```bash
cd ~/FreeDi && ./install.sh
```

</details>

<details id="reinstall">
  <summary>How do I reinstall FreeDi?</summary>
<br>
Simply run this command, to delete, download and install FreeDi again:

```bash
cd ~ && rm -rf FreeDi && git clone https://github.com/Phil1988/FreeDi ~/FreeDi && cd ~/FreeDi && ./install.sh
```

</details>

---

## Update Problems

<details id="update_fetch">
  <summary>I think I can't update to the latest commit</summary>
<br>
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

```bash
cd ~/FreeDi
git remote -v
git remote show origin
git config --get-all remote.origin.fetch
git rev-parse --abbrev-ref --symbolic-full-name @{u}
```

In most cases this will be enough to fetch the missing tags:

```bash
cd ~/FreeDi
git fetch --tags
```

Some don't see the branch refspec and need to add this:

```bash
cd ~/FreeDi
git config --add remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"
git config --add remote.origin.fetch "+refs/tags/*:refs/tags/*"
git fetch origin
```

</details>

<details id="software_conflicts">
  <summary>I have installed additional software (shaketune, Spoolman, etc.) and FreeDi doesn't start since</summary>
<br>
Some programs (especially shaketune) have been reported to cause problems.<br>
The reason is that FreeDi starts after Moonraker has been started, but other software cause moonraker to have a slower start or make it get "ready" at a later point.<br>
To overcome this, please increase the starting delay of FreeDi to make sure it starts when moonraker is really "ready".
<br><br>
Please do this:

```bash
sudo nano /etc/systemd/system/FreeDi.service
```

Change the delay to 15 at the following line:

```ini
ExecStartPre=/bin/sleep 15
```

Exit (CTRL+X), save the changes and reboot.
</details>

---

## Hardware-Specific Issues

<details id="toolhead_boot_only">
  <summary>My toolhead is only visible when in boot mode</summary>
<br>
This affects about 0.5% of users with a RP2040 toolhead MCU.<br>
The standard clock seems to be too fast for them, that's why CLKDIV4 needed to be used on klipper v0.12 (on FreeDi v1.x).<br>
For some reason this doesn't even work any more on klipper 0.13.0-154.<br>
There is no higher divider selectable on the menuconfig pre-compiling, so I made a "special" version for those affected.
<br><br>

**For X3 series on FreeDi 2.00 only:**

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
[flash_nuke.zip](https://github.com/user-attachments/files/21052187/flash_nuke.zip)
<br>
[SPECIAL_klipper_v0.13.0-154.zip](https://github.com/user-attachments/files/21052192/SPECIAL_klipper_v0.13.0-154.zip)
<br><br>
Then please do this:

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

<details id="safari_websocket">
  <summary>Safari shows "connecting to..." and gets stuck (macOS/iOS)</summary>
<br>

**Problem:**<br>
Safari on macOS 26.3 (Tahoe) and iOS 26.2 has known bugs with HTTP WebSocket connections. Users see "connecting to XXX.XXX.XXX.XXX" and need to use Cmd+Option+R (force reload) every time to access Mainsail.
<br><br>

**Root Cause:**<br>
Safari sends incorrect CONNECT requests instead of proper WebSocket upgrade requests when using HTTP. HTTPS resolves this issue.
<br><br>

**Choose Your Solution:**

### Quick Fix (HTTPS only - Port 443)
✅ **Pros:** Simple one-file replacement, no browser warnings<br>
❌ **Cons:** Only works on port 443, users must type `https://` manually, must update slicer connection settings
<br><br>

### Complete Solution (HTTP + HTTPS redirect)
✅ **Pros:** Users can still type `http://` (auto-redirects to HTTPS), works on both ports 80 and 443, no slicer changes needed<br>
❌ **Cons:** All browsers show a one-time security warning due to self-signed certificate (click "Advanced" → "Continue")
<br><br>

**Quick Workaround (not recommended):**<br>
Continue using HTTP and press Cmd+Option+R every time you reload the page in Safari.
<br><br>

---

### Quick Fix: HTTPS Only (Port 443)

**Download the file:**<br>
Download `mainsail` configuration file from the attached zip:
[mainsail.zip](https://github.com/user-attachments/files/25160655/mainsail.zip)
<br><br>



**Installation:**

1. Upload the `mainsail` file to your home directory (`~/`) using WinSCP or similar tool
2. Connect via SSH and run:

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

**Important:** Users must now access Mainsail via `https://XXX.XXX.XXX.XXX` instead of `http://XXX.XXX.XXX.XXX`. Update your slicer connection settings accordingly.
<br><br>

**To restore if needed:**

```bash
sudo cp /etc/nginx/sites-available/mainsail.backup /etc/nginx/sites-available/mainsail
sudo systemctl reload nginx
```

</details>

<details id="https_setup">
  <summary>Complete Solution: Enable HTTPS with HTTP redirect (Recommended)</summary>
<br>

This solution enables HTTPS with automatic HTTP-to-HTTPS redirect, so users can still type `http://XXX.XXX.XXX.XXX` and will be automatically redirected to the secure connection. No slicer configuration changes needed.
<br><br>

**Trade-off:** All browsers (Safari, Chrome, Firefox, Edge) will show a "Your connection is not private" security warning on **first visit only** because we use a self-signed certificate. Users click "Advanced" → "Continue" once, then everything works normally. This one-time warning affects all users equally, whereas the HTTP-only approach permanently breaks Safari.
<br><br>

**Why the warning?**<br>
The self-signed certificate warning is unavoidable without a trusted CA-signed certificate, which requires a public domain (not feasible for local IP addresses).
<br><br>

---

**Download the files:**<br>
Download these three files from via the attached zip:
- `mainsail` - nginx configuration
- `nginx-selfsigned.crt` - SSL certificate (10 year validity)
- `nginx-selfsigned.key` - SSL private key
[Safari_fix.zip](https://github.com/user-attachments/files/25160647/Safari_fix.zip)
<br><br>

**Installation:**

1. Upload all three files to your home directory (`~/`) using WinSCP or similar tool
2. Connect via SSH and run:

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

**Test in browser:**<br>
Open `http://XXX.XXX.XXX.XXX` (your printer IP) in any browser. You'll be automatically redirected to `https://` and see a security warning on first visit. Click "Show Details" / "Advanced" → "Visit this website" / "Continue". The Safari WebSocket problem is now fixed!
<br><br>

**To restore if needed:**

```bash
sudo cp /etc/nginx/sites-available/mainsail.backup /etc/nginx/sites-available/mainsail
sudo systemctl reload nginx
```

</details>


---

## Reverting to Stock

<details id="revert_stock">
  <summary>How to revert back to stock Qidi?</summary>
<br>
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

```bash
sudo systemctl stop FreeDi.service
cd ~/FreeDi/FreeDiLCD && sudo ~/klippy-env/bin/python3 start.py -debug -force_flash
```

Flash toolhead with the QIDI firmware.<br>
Flash mainboard MCU the QIDI firmware (using a microSD).<br>
Flash the stock QIDI OS to your EMMC.

</details>








<script> // Auto-open details when clicking anchor links document.addEventListener('DOMContentLoaded', function() { // Handle clicks on anchor links document.querySelectorAll('a[href^="#"]').forEach(anchor => { anchor.addEventListener('click', function(e) { const targetId = this.getAttribute('href').substring(1); const targetElement = document.getElementById(targetId); if (targetElement) { // Find and open all parent details elements let parent = targetElement.parentElement; while (parent) { if (parent.tagName === 'DETAILS') { parent.open = true; } parent = parent.parentElement; } } }); }); // Also handle direct URL hash on page load if (window.location.hash) { const targetId = window.location.hash.substring(1); const targetElement = document.getElementById(targetId); if (targetElement) { let parent = targetElement.parentElement; while (parent) { if (parent.tagName === 'DETAILS') { parent.open = true; } parent = parent.parentElement; } // Scroll to element after opening setTimeout(() => targetElement.scrollIntoView(), 100); } } }); </script>