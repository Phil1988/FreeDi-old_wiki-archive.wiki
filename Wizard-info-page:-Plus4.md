This page will provide helpful information to prepare for the toolhead update process.<br>

By following the wizard, you will be flashing the toolhead to the new klipper firmware version.<br>
This is an essential step to ensure compatibility with the new klipper version that FreeDi uses.<br>

Make sure that you have attached the ST-Link V2 your printer's USB port and the toolhead.<br>
If you are unsure how to do this, you may have skipped this mandatory step for your Plus4:<br>
https://github.com/Phil1988/FreeDi/wiki/Step-%232:-Flashing-the-toolhead-(Plus4)<br>

Once you have completed this, proceed with the next 2 steps:<br>

## Step #1: Flashing the katapult bootloader<br>
This step is fully automatic.<br>
The wizard will flash a precompiled katapult bootloader that FreeDi provides.<br>
With this bootloader, you will not need to use the ST-Link V2 for future klipper updates.<br>

Just click the "Install" button in the on-screen wizard, and it will do this for you.<br>
If anything goes wrong, the wizard will report this back.<br>

## Step #2: Flashing the klipper bootloader<br>
The second step is semi-automatic.<br>

1. Locate the the reset button on your toolhead.<br>
   ![image](https://github.com/user-attachments/assets/357230e5-d6a2-465e-9e25-d11b73f7ba56)<br>
   It might look different for your toolhead, as different revisions have been installed in the machines.<br>

2. Double tap the "reset" button (with something not conductive - a screwdriver is not good. Better use your fingers or a plastic/wooden piece).<br>

This process will request katapult (the bootloader we have just installed) to go into boot mode.<br>
In this mode, it is possible to install klipper.<br>
Just click the "Install" button in the on-screen wizard to do this for you.<br>
If anything goes wrong, the wizard will report this back.<br>

If you have trouble or find bugs, please get in touch with others in the FreeDi channel on GitHub:<br>
https://discord.com/invite/dWD6zppV6p<br>
Or open an issue here on GitHub :)