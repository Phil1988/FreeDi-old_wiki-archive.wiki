On each release, I will provide 2 firmware files and they are named like:
* X3SeriesLCDfirmware.tft
* X3SeriesLCDfirmware_legacy.tft
<br/>
Difference being the transmission speeds.<br/>
While the stock mainboard and screen are capable of transmitting at a high baud rate, there are some users that changed the mainboard (which may not).<br/>
<br/>
If you have NON stock hardware AND problems, please try the _legacy firmware and enable:

```
legacy_mode:True
```

in your config.ini