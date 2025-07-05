


<details>
  <summary>Instructions</summary>
</details>



<details>
  <summary>I updated, but something isn't working any more</summary>

When I release a new version, you will find them at the [release section](https://github.com/Phil1988/FreeDi/releases).
Normally you will find important release information there such as update and install notes.
Sometimes there will be even `announcements` at the issues section that additionally will pop up on your Mainsail notification bell.
Check this first before you update - thats why I use announcements :)

In any case: Check if the additional information/instructions I gave solves your problem.
If not, contact the community on discord or open an issue or a dicussion here on git.
</details>


<details>
  <summary>My toolhead only visbile when in boot mode</summary>

This affects about 0.5% of users with a RP2040 toolhead MCU.
The standard clock seems to be too fast for them, thats why CLKDIV4 needed to be used on klipper v0.12 (on FreeDi v1.x).
For some reason this doesnt even work any more on klipper 0.13.0-154.
There is no higher divider selecteble on the menuconfig pre-compiling, so I made a "special" version for those affected.

Please download these attached zip files and unpack it and upload the *.uf2 firmwares to your `/home/mks/` folder:

[flash_nuke.zip](https://github.com/user-attachments/files/21052187/flash_nuke.zip)

[SPECIAL_klipper_v0.13.0-154.zip](https://github.com/user-attachments/files/21052192/SPECIAL_klipper_v0.13.0-154.zip)

Then please do this:
```
# Put toolhead it in boot mode: Remove back cover, hold boot, click reset, release both

# stop klipper so the USB device is free
sudo systemctl stop klipper.service

# unmount if it happens to be mounted; message will show if not mounted
sudo umount /flash_mount
sudo umount /dev/sda1

# run lsblk and look for the UF2 drive with 128MB size (e.g. /dev/sda1)
lsblk -o NAME,SIZE,LABEL,MOUNTPOINT

# create mount poin tmount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
sudo mkdir -p /flash_mount
sudo mount /dev/sda1 /flash_mount

# check that the drive is readable
ls /flash_mount/INFO_UF2.TXT

# THE FIRST IMPORTANT STEP: erase the current_firmware
sudo cp ~/flash_nuke.uf2 /flash_mount

# create mount poin tmount the Toolhead - ATTENTION! Check and adjust the path /dev/sda1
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