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
