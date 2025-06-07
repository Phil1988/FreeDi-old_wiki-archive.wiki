### We will now prepare everything to flash your toolhead MCU.

By following this process you **will not** need to take the toolhead apart and solder pins to the toolhead daughter-board. <br>
(Qidi calls it "Adapter Plate").<br>

The time has come to take the needed hardware:
<table>
    <tr>
        <td>Additional hardware required</td>
        <td>Image</td>
    </tr>
    <tr>
        <td>ST-Link V2 programmer</td>
        <td><img src="https://github.com/user-attachments/assets/6e746479-5f31-465c-99f1-8d777ef1a58e" alt="USB Breakout Cable"></td>
    </tr>
    <tr>
        <td>8 pieces male to female jumper wires (20cm) </td>
        <td><img src="https://github.com/user-attachments/assets/11fc4609-409d-4041-a927-ff5fd5566361" alt="Jumper Wires"></td>
    </tr>
    <tr>
        <td>A Cable tie</td>
        <td><img src="https://github.com/user-attachments/assets/592d7c43-9eaa-4823-b355-977059127764" alt="Cable tie"></td>
    </tr>
</table>



1. **Make sure your printer is turned off to avoid causing a short.** <br>
2. **Remove the backcover of the toolhead by sliding it up.** <br>
3. **Make 4 long wires by stacking two of each jumper cables.** <br><br>
  In my case I connected these to the ST-Link V2 prgrammer: <br>
  **Black -> GND** (not mandatory but recommended) <br> 
  **Green -> SWDIO** <br>
  **White -> SWCLK** <br>
  **Yello -> RST** (not mandatory but recommended) <br>
  ![image](https://github.com/user-attachments/assets/37edf62b-f096-4ef2-b101-64c2d642d865) <br>
  Please attach your wires accordingly and double check it.<br>

4. **Locate the serial pins on your toolhead board and carefully bend other cables away if they are in the way**:
  ![image](https://github.com/user-attachments/assets/15e125d0-f369-4a64-8788-7b03e384572e)

5. **Attach the male jumper pins like this:** <br>

  | Pin 5: Yellow -> RST       | Pin 3: White -> SWCLK | Pin 1: Green -> SWDIO |
  |-----------------------------|-----------------------|------------------------|
  | **Pin 6: Black -> GND**        | Pin 4: empty          | Pin 2: empty           |

  ![image](https://github.com/user-attachments/assets/f559350a-3960-4f91-9024-57dd254ab6bd)

6. **Since the cables are currently only loosely connected, take the cable tie and attach them to the side of the toolhead housing with slight tension.**<br>
  Make sure that each individual cable is under slight (!) tension.<br>
  This way we have a temporary secure connection to the toolhead daughter board.<br>
  ![image](https://github.com/user-attachments/assets/9dd7a6e7-cc6e-4894-b345-032542c1b95d)

Make sure your ST-Link V2 is **not connected** to the printers USB port before you proceed with the main guide (if the ST-Link is connected, it wont boot).<br>

When the guide asks you to start the printer, wait ~30 seconds for the system to finish booting and then attach the ST-Link V2 to the top USB port.<br>
It should look something like this:<br>
![image](https://github.com/user-attachments/assets/f5f4c067-42c2-4b67-b625-1dec3ccfdbf4)

Proceed with the rest of the installation guide.<br>
The wizzard will flash the the katapult bootloader (so you wont need the ST-Link any more in the future) and then the appropiate klipper firmware 😎<br>
This guy is a true magician ✨🧙✨

**Note:**
**When finished with the installation, dont forget to:**
* **remove the cable tie**
* **remove the ST-Link V2 from your toolhead and your printers USB port**

Now you can jump back to the installation guide:<br>
https://github.com/Phil1988/FreeDi/wiki/Tour-%231%3A-Installing-FreeDi


