In most cases a basic backup is totally sufficient and fine.<br>
However a full image backup never hurts and will help if you want to revert back to the the stock system...<br>
...for whatever insane reason you might have ;)

## Basic backup:

Use your favorite browser to access your printer.<br>
For the stock printer use the port 10088: http//YourPrintersIPaddess:10088<br>
For non stock printers no port (default 80): http//YourPrintersIPaddess


### On Fluidd (eg. for the stock system)
![image](https://github.com/user-attachments/assets/45cec16f-24d1-4a99-8ba5-0dae18e8f21f)
1. Go to Config [1]
2. Right-Click on each file in the list [2]
3. Click download to save each file [3]<br>
4. Save it somewhere, where you can find it later ;)


### On Mainsail
![image](https://github.com/user-attachments/assets/3f13d7f6-9036-4058-b3ec-4753a9ffcacb)
1. Go to Machine [1]
2. Check all the files in the config path [2]
3. Klick download to save the zip compressed config [3]
4. Save it somewhere, where you can find it later ;)


***
## Full image backup

1. Shutdown the printer and turn off the power via the switch on the back (or pull the plug).
2. Open the cover on the backside to get access to the mainboard.
3. Remove the two screws and detach the EMMC card:<br>
![image](https://github.com/user-attachments/assets/e7214313-a47c-49e1-9447-05c6b37a744a)
4. Use an EMMC card reader to connect it to your PC.
5. Open an imager software like Win32DiskImager and backup the entire EMMC by creating an *.img file:
![image](https://github.com/user-attachments/assets/7fe6c69c-62c4-4fac-b374-b71331954dbb)

## Next Chapter:

[Installation Tour #1: You have a stock system or want to start fresh (recommended)](https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Requirements)<br>
OR<br>
[Installation Tour #2: You have already installed a custom OS and only want to add FreeDi to get the Display funtionality](https://github.com/Phil1988/FreeDi/wiki/Tour-%232:-Requirements)
