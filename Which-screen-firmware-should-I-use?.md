Please make sure to read the [Interaction between software and the display](https://github.com/Phil1988/FreeDi/wiki/Interaction-between-software-and-the-display) chapter.<br>
<br>
On each release, I will provide 2 firmware files and they are named like:
* X3seriesLCD_firmware_v1.00.tft
* X3seriesLCD_firmware_v1.00_legacy.tft
<br/>
Difference being the transmission speeds.<br/>
While the stock mainboard and screen are capable of transmitting at a high baud rate, there are some users that changed the mainboard (which may not).<br/>
<br/>
If you have NON stock hardware AND problems, please try the _legacy firmware and change the baud parameter in the config.ini:

```
baud = 115200
```
