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
        <td>USB breakout cable</td>
        <td><img src="https://github.com/user-attachments/assets/82232ac5-9e77-4577-b439-0efc02e4ad47" alt="USB Breakout Cable"></td>
    </tr>
    <tr>
        <td>OR a combination of an USB breakout cable and male jumper wires</td>
        <td><img src="https://github.com/user-attachments/assets/74254717-f968-44a8-83ed-c621af713db4" alt="USB Breakout and Jumper Wires"></td>
    </tr>
    <tr>
        <td>A Cable tie</td>
        <td><img src="https://github.com/user-attachments/assets/592d7c43-9eaa-4823-b355-977059127764" alt="Cable tie"></td>
    </tr>
</table>

1. **Make sure your printer is turned off to avoid causing a short.** <br>
2. **Remove any attached USB drives/thumb sticks from your printer.**
3. **Remove the back cover of your toolhead, by removing the 4 screws.** <br>
  ![image](https://github.com/user-attachments/assets/50f6ab04-d56e-47c8-800d-f8e670e6df2d) <br>
  When the back cover is removed, you will found the toolhead board which looks similar to this: <br>
  ![image](https://github.com/user-attachments/assets/1a9d7e70-e3f0-4088-a9bd-d73564016c13) <br>

3. **Find the serial pins of your toolhead board.** <br>
  ![image](https://github.com/user-attachments/assets/a3ba31d1-8101-4bf6-899d-55b03f6c6e7e)

4. **Take your USB breakout cable and attach the male jumper connectors to the serial pins.**<br>
  The wire pinout will be like this:<br>
  ![image](https://github.com/user-attachments/assets/b9a85471-3ef4-422a-a7ed-3b46ed914e18) <br>
  **Red -> 5V** (dont use it, only needed in special cases) <br> 
  **Black -> GND** (not mandatory but recommended) <br>
  **Green -> D+** <br>
  **White -> D-** <br><br>
  When attached, it should look similar to this: <br>
  ![image](https://github.com/user-attachments/assets/9f155ac7-b1fd-4535-b4fa-43575eb9b7cc)

5. Since the cables are currently only loosely connected, take the cable tie and attach them to the upper wires with slight tension.<br>
  ![image](https://github.com/user-attachments/assets/0fdce9cf-d961-462d-bf28-85b405c49f82) <br>
  Double check and make sure that each individual cable is under slight (!) tension.<br>
  This way we have a temporary secure connection to the toolhead daughter board.<br>

6. Attach the other end of the USB breakout cable to your printers USB port.

Proceed with the rest of the installation guide.<br>
The wizard will flash the the katapult bootloader (so you wont need the USB breakout any more in the future) and then the appropiate klipper firmware 😎<br>
This guy is a true magician ✨🧙✨

**Note:**
**When finished with the installation, dont forget to:**
* **Shut the printer off (to not cause a short)**
* **Remove the cable tie**
* **Remove the USB breakout cable from your toolhead and your printers USB port**

Now you can jump back to the installation guide:<br>
https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Installing-FreeDi

Thanks @SlickChris and @benlye for providing pictures to create this page :)




