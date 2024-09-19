## Are there any bugs?
**Yes, there are some bugs in the software.**<br/>
I expect that.<br/>
<br/>
Despite spending countless hours testing the firmware to find and fix bugs,<br/>
my time is limited, and it's impossible to check every possible case :)<br/>
<br/>
If you come across any bugs, please open an issue and report them in as much detail as possible.<br/>
The more information you provide, the easier it will be for me to locate and fix the issue.<br/>
<br/>
At a minimum, please include the current LCD firmware version you're using and a step-by-step description of how to reproduce the bug.<br/>
It would also be helpful if you could check the terminal output and provide a screenshot of the error when it occurs.<br/>
<br/>
To gather this information, connect to your printer via a terminal application (e.g., PuTTY).<br/>

<details>
  <summary>Optional: If the screen software autostarts as boot</summary>

 If you took my image / run the install.py script / set it up on your own to let the screen software autostart <br>
you will need to stop the service first by running:
```
sudo systemctl stop X3seriesLCD.service
```
After that you can reboot the system and it should autostart again or simply start it manually by running:
```
sudo systemctl start X3seriesLCD.service
```
</details>





Then, run the following commands one by one in your terminal:
```
cd ~/X3seriesLCD && python3 start.py -debug
```



## Known bugs:
* If you homed your printer and restart klipper, the buttons on the screen dont turn back to gray.
* You cant connect to a WiFi with hidden SSID.
* You cant connect to an open/unprotected WiFi.
* API Key doesnt work, so using Fluidd might not be possible.
* Re-entering the "Network" menue might show a incorrect wifi list until you refresh it.


