The full image was created for the smallest 8GB storage space EMMC.<br>
If you flashed it to a larger storage device (eg. 32GB EMMC or USB stick) you cant use the whole space out of the box.<br>
To use the whole space availibe you have to expand the file system.<br>
<br>
This can be done in different ways:

<details>
  <summary>#1 using armbian-resize-filesystem (recommended) </summary>

Enable the automatic resizing of the filesystem on boot:<br>
`sudo systemctl enable armbian-resize-filesystem`

And restart the system to apply changes:<br>
`sudo reboot`

Please allow some time for the system to boot and to resize the file system.
This process needs some time and will be done while the system is running  (I have not measured it but I estimate something around 15-20min after booting).

</details>

<details>
  <summary>#2 using fdisk</summary>
Using fdisk to Resize the Partition
First, use fdisk to delete the existing partition and recreate it to use the full size of the disk without formatting:<br>

`fdisk /dev/mmcblk1  # Use fdisk to resize the partition`

After resizing the partition, use resize2fs to resize the filesystem:<br>
`resize2fs /dev/mmcblk1p2  # Resize the filesystem`

</details>

<details>
  <summary>#3 using parted</summary>

You can use parted as an alternative to fdisk for resizing the partition:
Resize the second partition on the device /dev/mmcblk1 to use 100% of the available space:<br>
`parted /dev/mmcblk1 resizepart 2 100%`

Then resizing the filesystem on the second partition /dev/mmcblk1p2 to use the newly expanded partition space:<br>
`resize2fs /dev/mmcblk1p2`
</details>


<details>
  <summary>#4 using growpart </summary>

Download the growpart utility:<br>
`wget https://raw.githubusercontent.com/canonical/cloud-utils/main/bin/growpart -P /usr/local/bin/`

Make the growpart script executable:<br>
`chmod +x /usr/local/bin/growpart`

Resize the partition to use the full available space:<br>
`growpart /dev/mmcblk1 2`

Resize the filesystem to match the partition:<br>
`resize2fs /dev/mmcblk1p2`

</details>

