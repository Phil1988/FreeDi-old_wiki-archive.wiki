To achieve the best print results, manual bed leveling is highly recommended.

## Why Bed Leveling is Important  
Out of the box, the print bed is often not perfectly level. An uneven bed can lead to poor and unreliable print results. If your bed is significantly tilted, this step is crucial to ensure high-quality and consistent prints.

## Steps to Level the Bed  

### 1. Measure the Bed and Calculate Screw Adjustments  
To calculate the necessary adjustments for manual bed leveling, follow these steps:  
1. Open the **CONSOLE** in your Klipper interface.  
2. Enter the following commands:  
   G28  
   SCREWS_TILT_CALCULATE  
3. Klipper will measure the bed and provide screw adjustment instructions.  


### 2. Interpret the Output  
You will see output similar to this example:  
Recv: // front right screw : x=292.0, y=38.0, z=2.36000 : adjust CW 02:15  

Here’s what this means:  
- **Screw location**: `front right screw` specifies which screw to adjust.  
- **Adjustment direction**: `CW` means "Clockwise", `CCW` means "Counterclockwise".  
- **Adjustment amount**: `02:15` refers to "2 full turns and 15 minutes".  
  - *Note*: "Minutes" represent divisions on a clock face. For example:  
    - `02:00` = 2 full turns.  
    - `02:15` = 2 full turns + 1/4 turn (15 minutes).  

Adjust the indicated screw as described in the output.  

For detailed information, see the [Klipper Bed Leveling Guide](https://www.klipper3d.org/Manual_Level.html#adjusting-bed-leveling-screws-using-the-bed-probe).  


### 3. Adjust the Screws  
Using the instructions from the previous step, adjust each screw manually. Turn them precisely according to the specified number of full turns and minutes.  


### 4. Perform a Final Measurement  
Once all screws have been adjusted, perform another measurement to verify the bed is level.  

1. Open the **CONSOLE** again and re-enter the commands:  
   G28  
   SCREWS_TILT_CALCULATE  
2. Check the new output.  

### Target Result:  
- A good result is achieved when all adjustment values are below **6 minutes**.  


By following these steps, your print bed should now be properly leveled, ensuring better and more reliable print results.
