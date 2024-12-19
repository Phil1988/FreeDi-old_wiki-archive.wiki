Please make sure to read the [Interaction between software and the display](https://github.com/Phil1988/FreeDi/wiki/Interaction-between-software-and-the-display) chapter.<br>
<br>
On firmwares v1.20 and newer, the screen firmwares support different printer models and transmission rates (baud rates).<br>
They are only differen by the screen resolution and named like:
* x-plus_x-max3_stable_v1.20.tft
* x-plus_x-max3_beta_v1.201.tft
* x-smart_stable_v1.20.tft
* x-smart_beta_v1.201.tft

This is not important for you, as the screen firmware will automatically detect the firmware currently on your system and on your screen.
If necessary, it will flash the screen with the right firmware on its own via serial connection.<br>
No need to use a microSD card any more and do some hand acrobatics ;)<br>







<br>
On firmwares up to v1.03, I provided 2 firmware files and they are named like:
* X3seriesLCD_firmware_v1.00.tft
* X3seriesLCD_firmware_v1.00_legacy.tft
<br/>
Difference being the transmission speeds (baud rate).<br/>
While the stock mainboard and screen are capable of transmitting at a high baud rate, there are some users that changed the mainboard (which may not).<br/>
<br/>
If you have NON stock hardware AND problems, please try the _legacy firmware and change the baud parameter in the config.ini:

```
baud = 115200
```
