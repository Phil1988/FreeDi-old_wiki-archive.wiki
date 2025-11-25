If you reached this page, I suppose you installed everything successfully.<br>
Now you need to do some checks before using the printer.<br>

In this section I will provide printer configs for the basic functions.<br/>
These are clean and optimized configs and will work with stock X3 series printers.<br/>

If you find any mistakes/errors or if you want to add/improve something:<br/>
Please share it with us (open a ticket here on github or reach out to me via discord). <br>
I am very willing to add and improve it further so everyone can benefit from it

Improvements over the stock config:
* It's clean. No more garbage sections.
* Components are clearly named.
* Dangerous parts have been rewritten (homing one axis will not enable you to run into the print head or against the bottom)
* Many optimizations like, faster bed meshing, better print start/end/cancel macros, etc
* Shrinked down config without multiple includes for a clear structure

I will also provide a collection for addons like:
* A camera
* Telegram bot
* Adding Klippain Shake&Tune
* Different probes (euclid, BDsensor, cartographer)
* And more

You will find "generic" config files availible at the [config sectio](https://github.com/Phil1988/FreeDi/tree/main/config_section).<br>
These beeing included in the full image releases already.<br>

The following sections are meant to help you adjusting the config for your printer.<br>

### Slicer settings
<details>
  <summary>Show the slicer section</summary>
<br>
As FreeDi is using the default port 80 (not the custom Qidi port 10088), you may have to adjust your slicer connection.<br>
<br>

**For Orca Slicer:**
1. Open the "Connection"
2. Enter your **IP**, click **Test** and confim with **OK**.
  ![image](https://github.com/user-attachments/assets/f6875314-8541-4353-add0-9519568f4251)

<br>

**For QIDI Slicer:**
1. Go to **Printer Settings**.
2. Change the Host Type to **"Klipper (via Moonraker)**
3. Enter your **IP**, click **Test** and confim with **OK**.
  ![image](https://github.com/user-attachments/assets/f3881e12-36a6-4dfe-a155-1e55cb45b1cc)

</details>


### Improving thumbnail quality
<details>
  <summary>Show the thumbnail section</summary>

<br>
This is not a must, but if you change it, you will experience better thumbnail quality because no resize has to be done.<br>
<br>

**For X-Plus 3 and X-Max 3 users:**
<br>
Use 300x300px and 96x96px thumbnails:<br>
`300x300/PNG, 96x96/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/02feee20-8d18-4180-8afb-ed2be5b3f367)
<br>
<br>
**For Qidi Slicer**:<br>
![image](https://github.com/user-attachments/assets/f7246eec-3c11-4530-a293-5764f039577d)
<br>
<br>

**For X-Smart3 and Q1 Pro users:**
<br>
Use 150x150px and 48x48px thumbnails:<br>
`150x150/PNG, 48x48/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/63cbf766-2f1c-43a4-94d2-5e573a58a876)
<br>
<br>
**For Qidi Slicer**:<br>
![image](https://github.com/user-attachments/assets/9c0a5f83-f551-4ef2-83cc-c06876d6214d)

</details>

### Show layer count at the display (for v2.00 and higher)
<details>
  <summary>Show the thumbnail section</summary>

The Slicers dont add layer information to the gcode by default. <br>
To add this, open your Slicer and go to the "Machine G-code" menue. <br>
There you will find a "Start G-code" field. <br>
Paste this line at the beginning of your "start G-code" section: <br>
```
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
```

Then past this at the very end of your "end G-Code" section:
```
; total layers count = [total_layer_count]
```

The final step is to add this to your "Layer change G-code" / "After layer change G-code" (some Silcers name it differently): <br>
```
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

Don't forget to save this profile so that your changes take effect :)

</details>

### Fans
<details>
  <summary>Open the fan section</summary>

<br>
The X-3 series was shipped with different mainboards.<br>
Please check if the fan on the back of your printer (the one cooling the mainboard) is running.<br>

If not, please add this to the fan section of your printer.cfg (thanks to [jhook-met](https://github.com/Phil1988/FreeDi/issues/8#issuecomment-2422702345)and jellypowered):

```
[temperature_fan MCU_fan]
sensor_type: temperature_host #This is what the MKS's Temperature sensor is known as.
pin: PC4                      #Set this to your fan pin
max_temp: 80.0                #Set below 85C, MCU can be damaged at 85C
target_temp: 45.0             #Set this to your preferred running temperature
min_temp: 0
shutdown_speed: 0.0
kick_start_time: 0.5
off_below: 0.19
max_speed: 1.0
min_speed: 0.0
control: pid
pid_Kp: 2.0
pid_Ki: 5.0
pid_Kd: 0.5
pid_deriv_time: 2.0
```

![image](https://github.com/user-attachments/assets/815a8201-a710-4032-9ac6-56f10d3509b5)
![image](https://github.com/user-attachments/assets/349219f4-d521-4f6a-80a5-10e00317a622)

Your board might have that on another pin and need to have other settings. <br>
To be on the safe side, compare it with the section `[heater_fan borad_fan]` from your backup cfg (If existent. If not, then your printer doesnt have it).<br>
<br>
Another missing entry might be the `[heater_fan hotend_fan2]` section, which is the 2nd controllable cold end fan for your toolhead.
Which can be included with something like this:

```
# Toolhead cooling fan
#tool head board fan
[heater_fan hotend_fan2]
pin:MKS_THR:gpio20
max_power: 1.0
kick_start_time: 0.5
heater: extruder
heater_temp: 50.0
fan_speed: 1.0
off_below: 0
```


</details>

### Steppers
<details>
  <summary>Open the stepper section</summary>

<br>
The X-3 series was shipped with different mainboards and steppers/drivers.<br>

Please check if the`run_current` in the printer.cfg is matching for your machine.

![image](https://github.com/user-attachments/assets/815a8201-a710-4032-9ac6-56f10d3509b5)
![image](https://github.com/user-attachments/assets/0aafc875-60fb-4105-b4b5-097998acb7da)

Do it by comparing the value with the one from the [backup](https://github.com/Phil1988/FreeDi/wiki/Why-creating-a-backup-is-important) that you did previously.

</details>

### Probes
<details>
  <summary>Open the probe section</summary>
<br>
The standard configuration for the inductive probe is

```
#####################################################################
# Probe
#####################################################################
[probe]
pin: ^!MKS_THR:gpio21
x_offset: 28
y_offset: 4.4
z_offset: 1.549
speed: 5
samples: 2
samples_result: average
sample_retract_dist: 0.7
samples_tolerance: 0.08
samples_tolerance_retries:3
```

Deopending on your (different) hardware you can use these pre configures:<br>

**BLtouch**<br>
If you have bltouch
```
#####################################################################
# Probe
#####################################################################
[bltouch]
sensor_pin:^MKS_THR:gpio21
control_pin:MKS_THR:gpio11
stow_on_each_sample: False
x_offset: 28
y_offset: 4.4
speed: 5

```
**Cartographer**<br>
If you have changed the stock probe to a [cartographer](https://github.com/cartographer-project/cartographer)
```
#####################################################################
# Probe
#####################################################################
[scanner]
serial: /dev/serial/by-id/usb-Cartographer_614e_06800F001943565039363120-if00
speed: 2.0
lift_speed: 5.0
backlash_comp: 0.02
x_offset: 0.
y_offset: 21.1
trigger_distance: 2.0
trigger_dive_threshold: 1.5
trigger_hysteresis: 0.006
cal_nozzle_z: 0.1
cal_floor: 0.1
cal_ceil:5.
cal_speed: 1.0
cal_move_speed: 10.
default_model_name: default
mesh_main_direction: x
mesh_cluster_size: 1
mesh_runs: 2
detect_threshold_z: 2000 # This needs tuning
calibration_method: tap
z_offset = -0.300
sensor: cartographer
probe_speed: 2.0
tap_location: 162.5,162.5 # set to center of bed
```


**BDsensor**<br>
If you have changed the stock probe to a [Bed_Distance_sensor](https://github.com/markniu/Bed_Distance_sensor).<br>
The BDsensor requires unfiltered sensor inputs to work, but the tool head THR-42 has all filtered inputs.<br>
To be done.<br>
**If you have a working config, please share it with us :)**<br>
```
#####################################################################
# Probe
#####################################################################
```

**Euclid probe**<br>
If you have changed the stock probe to an [Euclid probe](https://euclidprobe.github.io/).<br>
To be done.<br>
**If you have a working config, please share it with us :)**<br>
```
#####################################################################
# Probe
#####################################################################
```

</details>

### Webcam
<details>
  <summary>Open the webcam section</summary>

<br>
First you need to install crowsnest.<br>
SSH into your printer via putty or similar.<br>

Then use [kiauh](https://github.com/dw-0/kiauh) (installed on my images already):

```
./kiauh/kiauh.sh
```

![image](https://github.com/user-attachments/assets/bb71a4ab-8b01-4da4-a1be-67d4fd42c479)

I use the stable instead the v6 alpha -> 2 (No)

![image](https://github.com/user-attachments/assets/10c632f8-39f6-40ac-9864-e325ffc0bc2c)

Choose Install -> 1

![image](https://github.com/user-attachments/assets/22f7906a-d529-4b75-bd17-5deea067466b)

Install crowsnest -> 14

After the installation is finished, reboot the system and head to your config section to find the new created crowsnest.cfg.

![image](https://github.com/user-attachments/assets/c0f06593-f750-47e0-b8f4-e85c1ffc10ee)

The config section is different for each webcam and unique for the camera you use ([see](https://crowsnest.mainsail.xyz/configuration/cam-section)).
<br>
A good guide can be found at [obico.io](https://www.obico.io/blog/klipper-camera-mainsail/#device).<br>
You may also ask for help on the mainsail discord channel for your unique camera and ID. <br>
Its nothing that can be covered on a generic guide :)<br>

Here some references that might work for you:<br>
**Qidi camera**
```
#Sunplus Webcam
[cam QIDICAM]
mode: ustreamer                         # ustreamer - Provides mjpg and snapshots. (All devices)
                                        # camera-streamer - Provides webrtc, mjpg and snapshots. (rpi + Raspi OS based only)
enable_rtsp: false                      # If camera-streamer is used, this enables also usage of an rtsp server
rtsp_port: 8554                         # Set different ports for each device!
port: 8080                              # HTTP/MJPG Stream/Snapshot Port
device: /dev/video3                     # See Log for available devices
resolution: 1920x1080                   # widthxheight format
max_fps: 8                              # If Hardware Supports this it will be forced, otherwise ignored/coerced.
```

**Sunplus camera** [see](https://www.printables.com/model/724634-qidi-x-max-3-x-plus-3-camera-mount)
```
#Sunplus Webcam
[cam Sunplus]
mode: ustreamer                         # ustreamer - Provides mjpg and snapshots. (All devices)
                                        # camera-streamer - Provides webrtc, mjpg and snapshots. (rpi + Raspi OS based only)
enable_rtsp: false                      # If camera-streamer is used, this enables also usage of an rtsp server
rtsp_port: 8554                         # Set different ports for each device!
port: 8080                              # HTTP/MJPG Stream/Snapshot Port
device: /dev/video3                     # See Log for available devices
resolution: 800x600
max_fps: 8                              # If Hardware Supports this it will be forced, otherwise ignored/coerced.
```
**Logitech C270 webcam**
```
#Logitech C270
[cam Logitech ]
mode: ustreamer                         # ustreamer - Provides mjpg and snapshots. (All devices)
                                        # camera-streamer - Provides webrtc, mjpg and snapshots. (rpi + Raspi OS based only)
enable_rtsp: false                      # If camera-streamer is used, this enables also usage of an rtsp server
rtsp_port: 8554                         # Set different ports for each device!
port: 8080                              # HTTP/MJPG Stream/Snapshot Port
device: /dev/video3                     # See Log for available devices
resolution: 800x600
max_fps: 8                              # If Hardware Supports this it will be forced, otherwise ignored/coerced.
```
</details>


### BTT filament sensor V2
<details>
  <summary>Show the BTT filament sensor V2 section</summary>

<br>

Thanks **@dixie265** for this instruction (modified slightly by me):


Open your **printer.cfg** and comment out the following under `Filament runout sensor`

```
########################################
# Filament runout sensor
########################################
# [filament_switch_sensor filament]
# pause_on_runout: True
# runout_gcode:
           # PAUSE
           # SET_FILAMENT_SENSOR SENSOR=filament ENABLE=1
# event_delay: 3.0
# pause_delay: 0.5
# switch_pin: !PC1
```

Then add the following below:
```
#######################################################
#BTT SFS 2.0 Smart Filament Sensor Settings
#######################################################
[filament_switch_sensor filament] 
# Material Break Detection Sensor
switch_pin: ^PC1     
# Blue line, when there is no consumables in the material outage detection, 
# it is low level, and the IO pin is already a pull-up input.
pause_on_runout: False
runout_gcode:
  PAUSE # [pause_resume] is required in printer.cfg
  M117 Filament switch runout
insert_gcode:
  M117 Filament switch inserted


[filament_motion_sensor btt_encoder_sensor] 
# Blockage Detection Sensor
switch_pin: ^PC3     
# Green line, the level jumps once every 2.88mm movement of the clogging detection consumable, 
#and the IO pin is already a pull-up input.
detection_length: 15
extruder: extruder
pause_on_runout: False
runout_gcode:
  PAUSE # [pause_resume] is required in printer.cfg
  M117 Filament encoder runout
insert_gcode:
  M117 Filament encoder inserted


[gcode_macro SFS_on] # Add "SFS_on" to PRINT_START and RESUME
description: Enable Smart Filament Sensor
gcode:
    M117 ENABLING the Smart Filament Sensor
    G92 E0
    SET_FILAMENT_SENSOR SENSOR=btt_encoder_sensor ENABLE=1 
          # Put your motion encoder sensor's name after SENSOR=
          SET_FILAMENT_SENSOR SENSOR=filament ENABLE=1 
          # Put your filament sensor's name after SENSOR=

[gcode_macro SFS_off] # Add "SFS_off" to PRINT_END, PAUSE and CANCEL_PRINT
description: Disable Smart Filament Sensor 
gcode:
    M117 DISABLING the Smart Filament Sensor
    G92 E0
    SET_FILAMENT_SENSOR SENSOR=btt_encoder_sensor ENABLE=0 
      # Put your motion encoder sensor's name after SENSOR=
      SET_FILAMENT_SENSOR SENSOR=filament ENABLE=0 
      # Put your filament sensor's name after SENSOR=
```
That's it for **printer.cfg**. Save and reboot.
<br>
<br>
Open the **macros.cfg** and add this under the basic macros:

In the [gcode_macro PRINT_START] add<br>
```
SFS_on
```

In the [gcode_macro PRINT_END] add<br>
```
SFS_off
```

In the [gcode_macro PAUSE] add<br>
```
SFS_off
```

In the [gcode_macro RESUME] add<br>
```
SFS_on
```

In the [gcode_macro CANCEL_PRINT] add<br>
```
SFS_off
```

<br>


In **Orca**Slicer, go to **Prepair**-> **Printer settings** ->**Machine G-code**:<br>
Add this to your machine **start G-code**: 
```
SFS_on
```

Add this to your machine **end G-code**:    
```
SFS_off
```

</details>


### Auto-generated section on the end of the printer.cfg
<details>
  <summary>Show the auto-generated section</summary>

<br>
In your backup printer.cfg you will fing this section at the end:<br>

```
#*# <---------------------- SAVE_CONFIG ---------------------->
#*# DO NOT EDIT THIS BLOCK OR BELOW. The contents are auto-generated.
#*#
```
This is an auto-generated section that klipper insert when you eg. do a probe calibration, mesh the bed, do input shaping, etc..<br>
The `#*#` is a marker for the parser to notice.<br>
Please dont transfer this section (at all) to your new printer config.<br>
It will be auto-generated with the right values when you do the mentioned calibrations.<br>

</details>