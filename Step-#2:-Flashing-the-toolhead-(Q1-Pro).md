[Note]: I dont have any real life picture of this process.<br>
It would be nice if anyone who is following this guide can take pictures and send them to me.<br>
This will help others to follow the required steps :)

### We will now prepare everything to flash your toolhead MCU.

By following this process you **will not** need to take the toolhead apart and solder pins to the toolhead daughter-board. <br>
(Qidi calls it "Adapter Plate").<br>

The time has come to take the needed hardware:
* USB breakout cable <br>
* 4 (15cm) male to male Dupont jumper cables (or any combination that lets you build a ~30cm female to male contact wire) 
* One cable tie

The wire pinout will be like this:<br>
![image](https://github.com/user-attachments/assets/1b6f6e52-24db-4d8e-9547-b17f5db77077)

Make sure your printer is turned off to avoid causing a short. <br>
Attach the jumper cables to your USB breakout cable and put it into your printers USB port.<br>
Remove the back cover of your toolhead<br>

Locate the Serial pins on your toolhead board and carefully bend other cables away if they are in the way:

Since the cables are currently only loosely connected, take the cable tie and attach them to the side of the toolhead housing with slight tension.<br>
Make sure that each individual cable is under slight (!) tension.<br>
This way we have a temporary secure connection to the toolhead daughter board.<br>

Proceed with the rest of the installation guide.<br>
The wizard will flash the the katapult bootloader (so you wont need the USB breakout any more in the future) and then the appropiate klipper firmware 😎<br>
This guy is a true magician ✨🧙✨

Now you can jump back to the installation guide:<br>
https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Installing-FreeDi







