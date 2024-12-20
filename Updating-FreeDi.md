The update process has changed.

### You are at least on firmware v1.20:
If you are at least on firmware v1.20 you can update with just one click.<br>
Simply go to the Machine tab and klick on "UPDATE":
![image](https://github.com/user-attachments/assets/fd421f75-29d3-4968-bf5b-04f3600abee8)

The new release will be downloaded and the FreeDi service will be restarted.<br>
If your screen firmware needs to be updated, it will automatically send the firmware to the screen and update it.<br>
This needs ~4min to finish.<br>
After this a reboot of the system is recommended but not mandatory.

### You are on a firmware lower than 1.20 and you want to update to v1.20 or newer:
<details>
  <summary>Click here for the guide</summary>
<br>

1. First, open your printer.cfg:

![image](https://github.com/user-attachments/assets/815a8201-a710-4032-9ac6-56f10d3509b5)

Insert this section to it:
```
[freedi]
# Printer model. Currently supported: x-smart3, x-plus3, x-max3, q1-pro, plus4
printer_model: x-max3
# Baud rate for serial communication. Stock mainboard with standard firmware: 921600 | Legacy firmware: 115200
baudrate: 921600
# Serial port for the LCD. Stock: /dev/ttyS1 | USB<->TTL adapter: /dev/ttyUSB0 | BTT Manta M5P: /dev/ttyS0
serial_port: /dev/ttyS1
# URL of the printer service
url: 127.0.0.1
# API key for the printer
api_key: XXXXXX
# Path to the Klippy socket file
klippy_socket: /home/mks/printer_data/comms/klippy.sock
# Specify if you want to use the stable or beta channel. Caution: beta firmwares have more potential to have bugs.
channel: stable
```
![image](https://github.com/user-attachments/assets/21e58ee1-60cc-4695-aec4-7198ac81c45e)

**Dont forget to modify it according to your machine ;)**

Then click "SAVE & RESTART":
![image](https://github.com/user-attachments/assets/e10c2277-d1cd-4f70-bba3-ba8917cd660f)


You will get a error message, because klipper doesnt know this section (yet):
![image](https://github.com/user-attachments/assets/edd86458-ead7-4d53-b070-75d258afae69)


2. SSH to your printer (eg. via putty) and run these commands to create and activate the right virtual environment and install packages:
```
python3 -m venv ~/klippy-env
source ~/klippy-env/bin/activate
pip install numpy matplotlib
sudo apt install libatlas-base-dev libopenblas-dev
deactivate
```

3. Lets get rid of the old X3seriesLCD service - it was nice, but bye!<br>
   This project supports more then only the X3 series now:
```
sudo systemctl stop X3seriesLCD.service
sudo systemctl disable X3seriesLCD.service
```

4. Everything is setup now, so lets download and install FreeDi:
```
git clone --filter=blob:none --sparse https://github.com/Phil1988/FreeDi FreeDi
cd FreeDi/
chmod +x install.sh
./install.sh
```

5. This will update the screen firmware as well as soon as the FreeDi service started.<br>
   This will take ~4min to complete.

</details>


### You are on a firmware lower than 1.20 and you want to update to a firmware lower than v1.20:
<details>
  <summary>Click here for the guide</summary>
<br>
<br>
The update process depents on weather there are:<br>
**A: Only changes at the software (on your operating system)**<br>
**B: Only changes at the screen firmware**<br>
**C: Both have been changed**<br>


### A: Updating the software
1. Use your favorite SFTP Client (eg. WinSCP) and connect to your printer
2. Go to ~/X3seriesLCD (from root its /home/mks/X3seriesLCD/)<br>
Replace these files on your printer:
- main.cpython-311-aarch64-linux-gnu.so
- printer.cpython-311-aarch64-linux-gnu.so
- lcd.cpython-311-aarch64-linux-gnu.so


### B: Updating the screen
1. Copy the latest *.tft file to a microSD card
2. Turn off your printer.
3. Insert the microSD card into your screens sd card slot.
4. Turn on your printer.
The flash process will start automatically:<br>
![image](https://github.com/user-attachments/assets/c37da044-5ae7-4d99-9e8f-1d8914d51b5d)
5. Wait until you see "update successed" (no typo - its an error in the bootloader of the tft from the manufacturer)<br>
![image](https://github.com/user-attachments/assets/d9850516-8b89-4595-9c76-ca9c38c886f9)
6. Turn off your printer.
7. Remove the microSD card.
8. Turn on your printer.
</details>