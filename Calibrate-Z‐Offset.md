Calibrating the Z-offset is **mandatory**.
This ensures proper first-layer adhesion and consistent print quality.


### 1. Using the Display Menu (recommended)


## Methods to Calibrate the Z-Offset

There are 3 ways to calibrate the Z-offset:

### 1. Using the Display Menu (recommended)
Follow these steps:
- Go to **"Gear Icon"** -> **Advanced** -> **Next Page** -> Click on **"Z-Offset"**.<br>
![image](https://github.com/user-attachments/assets/4f887735-8a59-4ac5-98f9-0d7707df0673)

- The printer will automatically start **PROBE_CALIBRATE** and show this screen:<br>
![image](https://github.com/user-attachments/assets/1590f08e-8376-46da-98fa-8c35d160ebfe)


Use the card provided by Qidi or a piece of paper to raise or lower the nozzle until you feel light resistance when moving the paper.

Once you’ve reached the correct position, confirm the Z-offset.

---

### 2. Using the Console in Mainsail  
This method is similar to the previous one but requires starting the calibration from the **Console**.  
Enter the following commands in the Console to start the calibration:<br>
```
G28
G1 X100 Y100
PROBE_CALIBRATE
```
---

### 3. Using a Macro in Mainsail
You can also initiate the Z-offset calibration by using the **"CALIBRATE Z OFFSET"** macro in Mainsail. The process is identical to the previous method.

Starting from FreeDi v1.40, a macro for bed leveling is included in the preconfigured images. Users who have been using it for a while can add this section to their `macro.cfg` to enable the feature:
```
# Probe Calibration
# For more information, see https://www.klipper3d.org/Probe_Calibrate.html
[gcode_macro CALIBRATE_Z_OFFSET]
description: "Calibrate the Z offset using the probe"
gcode:
    {% set max_x = printer.configfile.config["stepper_x"]["position_max"]|float %}
    {% set max_y = printer.configfile.config["stepper_y"]["position_max"]|float %}

    G28                                                                                                         ; Home all
    G0 Z10                                                                                                      ; Increase z clearance
    G0 X{max_x/2} Y{max_y-40} F6000                                                                             ; Move to bed center 
    PROBE_CALIBRATE                                                                                             ; Perform a probe calibration
```

![image](https://github.com/user-attachments/assets/366b46bd-ecb0-46cb-a658-2cd70ef28032)


By following one of these methods, you'll be able to successfully calibrate your Z-offset, ensuring your printer produces consistent and high-quality prints.

## Why not using auto-z-calibrate?

The Q1 Pro and Plus4 comes with 4 piezo sensors under the print bed. <br>
In theory this would make it possible to measure the z-offset automatically. <br>
In reality this does not work reliably for all users. <br>
I [tested](https://github.com/frap129/qidi_auto_z_offset/issues/9#issuecomment-2868990054) the [qidi_auto_z_offset adaption of frap129](https://github.com/frap129/qidi_auto_z_offset) to make it availible for open klipper systems.. <br>
It did not work on my Plus4 so I did not include it, but I have to say that it also didnt work on my Plus4 when it was a new unmodified (stock) system. <br>
If you want to play with it, you can go and check the [auto_z_offset] section in the printer.cfg. <br>
It does work for some users, but I can not include something, that I cant test myself and additionally does only work for a fraction of users :). <br>