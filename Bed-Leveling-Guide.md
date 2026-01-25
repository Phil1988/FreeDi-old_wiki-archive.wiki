# Bed Leveling Guide

Manual bed leveling is the foundation for reliable, high-quality prints and highly recommended.

> **⚠️ Quick Context:** This guide covers **manual bed leveling** (adjusting screws to make the bed parallel). We create a bed mesh *before* leveling to measure how tilted the bed is, not to compensate for it. Bed meshing happens automatically during prints after you've leveled manually.

## Why Bed Leveling is Important  
Out of the box, the print bed is often not perfectly level. An uneven bed can lead to poor and unreliable print results. If your bed is significantly tilted, this step is crucial to ensure high-quality and consistent prints.

## Steps to Level the Bed  

### 1. Measure the Bed and Calculate Screw Adjustments  
To calculate the necessary adjustments for manual bed leveling, follow these steps:  

1. **Make sure you have the print bed attached.**

2. (Optional) Do a bed mesh for a nice before and after comparison 😉 <br>
    Home:<br>
    ![image](https://github.com/user-attachments/assets/270cbea6-6d31-4e40-9e1b-dfba64c7a992)<br>
    Start the meshing:<br>
    ![image](https://github.com/user-attachments/assets/8e203f46-61c6-4e69-b90c-06202c71e910)<br>
    Give it a name (eg "before_leveling"):<br>
    ![image](https://github.com/user-attachments/assets/024139fa-e740-4e44-a3be-1710fb497927)<br>
    Save it:<br>
    ![image](https://github.com/user-attachments/assets/fa1b8885-8592-4e42-9b17-1ddb5a46b18c)

3. 1. Start the Bed Level Macro:<br>
  ![image](https://github.com/user-attachments/assets/58c0b149-e9df-4c8a-97b8-a841c036cf83)

      If you dont have that macro, open the **CONSOLE** in your Klipper interface.  
      Enter the following commands:  
      ```
      G28
      SCREWS_TILT_CALCULATE
      ```
    2. Klipper will measure the bed and outputs the screw adjustment instructions:<br>
  ![image](https://github.com/user-attachments/assets/a13ba5e9-bae6-46fd-a209-ac380d4c5a44)


### 2. Interpret the Output  
You will see output similar to this example:  
![image](https://github.com/user-attachments/assets/a7d7a8f4-ecd6-4551-84e4-a8b6f701c06a)

Or in the Console:
```
rear left screw : x=36.0, y=292.0, z=1.59150 : adjust CW 02:07
```

Here’s what this means:  
- **Screw location**: `rear left screw` specifies which screw to adjust.  
- **Adjustment direction**: See the icon or read the console `CW` means "Clockwise", `CCW` means "Counterclockwise".  
- **Adjustment amount**: refers to a clock and `02:07` means "2 full turns and 7 minutes".  
  - **Example**: "Minutes" represent divisions on a clock face. For example:  
    - `02:00` = 2 full turns.  
    - `02:15` = 2 full turns + 1/4 turn (15 minutes).  
    - `02:07` = 2 full turns + 1/8 turn (7 minutes).  

For detailed information, see the [Klipper Bed Leveling Guide](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe).  


### 3. Adjust the Screws

#### For the X3 series (X-Smart 3, X-Plus 3, X-Max 3)
Lower the bed manually to about half way down.<br>
Remove the printing plate.<br>
You will see 4 screws for the bed - they need to be adjusted.<br>
They are countered with a nut from the bottom side, so losen it.<br>
Using the instructions from the previous step, adjust each screw manually.<br>
Turn the screws them precisely according to the specified number of full turns and minutes.<br>
**"One turn clockwise"** means: One turn clockwise looking "from your screwdriver to the screw".<br>


When finished: Reattach the print bed ;)

#### For the Q1 Pro and Plus4
Using the instructions from the previous step, adjust the print bed using the knobs on the bottom side.<br>
Turn the knobs precisely according to the specified number of full turns and minutes.<br>
One turn clockwise means: One turn clockwise looking "upside down" to the knob.<br>



### 4. Perform a Final Measurement  
Once all screws have been adjusted, perform another measurement to verify the bed is level.  

1. Open the **CONSOLE** again and re-enter the commands:  
   G28  
   SCREWS_TILT_CALCULATE  
2. Check the new output.  

### Target Result:  
- A good result is achieved when all adjustment values are below **6 minutes**.  

### Optional:  
- Do another mesh calibration and name it "after_leveling" for a nice comparison 😉


By following these steps, your print bed should now be properly leveled, ensuring better and more reliable print results.

---

**Next Step:** [Z-Offset Calibration (Coarse) →](https://github.com/Phil1988/FreeDi/wiki/Z%E2%80%90Offset-Calibration-(Coarse))