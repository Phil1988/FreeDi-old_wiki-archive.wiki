The full image was created for the smallest 8GB storage space EMMC.<br>
If you flashed it to a larger storage device (eg. 32GB EMMC or USB stick) you cant use the whole space out of the box.<br>
To use the whole space availibe you have to expand the file system.<br>
<br>
This can be done in different ways:

<details>
  <summary>#1 using fdisk</summary>
Using fdisk to Resize the Partition
First, use fdisk to delete the existing partition and recreate it to use the full size of the disk without formatting:
`fdisk /dev/mmcblk1  # Use fdisk to resize the partition`

After resizing the partition, use resize2fs to resize the filesystem:
`resize2fs /dev/mmcblk1p2  # Resize the filesystem`
</details>

<details>
  <summary>#2 using parted</summary>

You can use parted as an alternative to fdisk for resizing the partition:
Resize the second partition on the device /dev/mmcblk1 to use 100% of the available space:
`parted /dev/mmcblk1 resizepart 2 100%`

Then resizing the filesystem on the second partition /dev/mmcblk1p2 to use the newly expanded partition space:
`resize2fs /dev/mmcblk1p2`

</details>


<details>
  <summary>#3 using growpart </summary>


Download the growpart utility
`wget https://raw.githubusercontent.com/canonical/cloud-utils/main/bin/growpart -P /usr/local/bin/`

Make the growpart script executable:
`chmod +x /usr/local/bin/growpart`

Resize the partition to use the full available space:
`growpart /dev/mmcblk1 2`

Resize the filesystem to match the partition:
`resize2fs /dev/mmcblk1p2`



wget https://raw.githubusercontent.com/canonical/cloud-utils/main/bin/growpart -P /usr/local/bin/
chmod +x /usr/local/bin/growpart
growpart /dev/mmcblk1 2
resize2fs /dev/mmcblk1p2
</details>