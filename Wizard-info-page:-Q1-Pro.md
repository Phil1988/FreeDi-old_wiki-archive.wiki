This page will provide helpful information to prepare for the toolhead update process.<br>

By following the wizard, you will be flashing the toolhead to the new Klipper firmware version.<br>
This is an essential step to make it compatible with the new Klipper version that FreeDi uses.<br>

This will be done in 2 steps:<br>

## Step #1: Flashing the Katapult Bootloader<br>
This step is fully automatic.<br>
The wizard will wipe your toolhead partition first to make sure there are no Klipper leftovers on your board.<br>
Then it will flash a precompiled Katapult bootloader that FreeDi provides.<br>
With this bootloader, you will not need to use the USB breakout cable for future Klipper updates.<br>

Just click the "Install" button in the on-screen wizard, and it will do this for you.<br>
If anything goes wrong, the wizard will report this back.<br>

## Step #2: Flashing the Klipper Bootloader<br>
The second step is semi-automatic.<br>

1. Locate the boot and the reset button on your toolhead.<br>
   ![image](https://github.com/user-attachments/assets/0326958d-7075-4b95-9b4a-4a74b28d0013)<br>
   It might look different for your toolhead, as different revisions have been installed in the machines.<br>

2. Press and hold the "boot" button.<br>
3. Press and release the "reset" button.<br>
4. Release the "boot" button.<br>

This process will request Katapult (the bootloader we have just installed) to go into boot mode.<br>
In this mode, it is possible to install Klipper.<br>
Just click the "Install" button in the on-screen wizard to do this for you.<br>
If anything goes wrong, the wizard will report this back.<br>

If you have trouble or find bugs, please get in touch with others in the FreeDi channel on GitHub:<br>
https://discord.com/invite/dWD6zppV6p<br>
Or open an issue here on GitHub :)