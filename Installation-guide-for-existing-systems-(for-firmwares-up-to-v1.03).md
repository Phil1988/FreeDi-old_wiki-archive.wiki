This is a step by step guide how to enable the stock screen if you are already on mainline Klipper with a recent armbian system.<br/>
If you dont know, I have a [guide](https://github.com/Phil1988/FreeQIDI) how to do that on your own.<br/>


## #1: Flash the display with my X3SeriesLCD firmware

To flash the display firmware you will need a microSD card as FAT32 (not lager in size then 32GB – maybe larger sized SD-cards will work if you create a partition not larger then 32GB).<br/>

1. Take the [matching](https://github.com/Phil1988/FreeDi/wiki/Interaction-between-software-and-the-display) firmware from the [screen_firmwares directory](https://github.com/Phil1988/FreeDi/tree/main/screen_firmwares)<br>
([unsure which one to use?](https://github.com/Phil1988/FreeDi/wiki/Which-screen-firmware-should-I-use%3F))<br>
2. Copy the screen firmware (*.tft) file to the sd card.<br>
3. Make sure there is only the *.tft file on the sd card.<br>
4. Switch off the printer.<br>
5. Insert the sd card into the screens sd slot.<br>
It is located on the backside of the screen and a bit hidden at the first sight.<br>
You can see it "from the inside" of your print volume.<br>
6. Turn the printer on.<br>
7. The screen will tell you that its flashing - wait patiently untill "updated successed" is visible. (not a typo)<br>
8. Switch off the printer.<br>
9. Remove the sd card.<br>
</details>

## #2: Prepare your printer configuration:
We need to change your printer.cfg a bit, so that the screen software can find the right parameters from the moonraker API.
I recommend backing up your klipper config.
Make sure you have these sections (or rename existing) and they are correctly configured in ypir printer.cfg (or the included files):

```
[extruder]  -   (obvious... shouldnt need to change)
[heater_bed]  -   (obvious... shouldnt need to change)
[heater_generic chamber]
[output_pin partfan]
[output_pin sidefan]
[output_pin filterfan]
[output_pin caselight]
[filament_switch_sensor filament]
```

You will need to setup 3 macros:
First macro is to renam the fans and mandatory:
```
[gcode_macro M106]
gcode:
    {% if params.P is defined %}
      {% if params.S is defined %}
        {% if (params.P|int) == 0 %}
          SET_PIN PIN=partfan VALUE={params.S|int}
        {% elif (params.P|int) == 2 %}
          SET_PIN PIN=sidefan VALUE={params.S|int}
        {% elif (params.P|int) == 3 %}
          SET_PIN PIN=filterfan VALUE={params.S|int}
        {% else %}
          SET_PIN PIN=fan{params.P|int} VALUE={params.S|int}
        {% endif %}
      {% else %}
        {% if (params.P|int) == 0 %}
          SET_PIN PIN=partfan VALUE=255
        {% elif (params.P|int) == 2 %}
          SET_PIN PIN=sidefan VALUE=255
        {% elif (params.P|int) == 3 %}
          SET_PIN PIN=filterfan VALUE=255
        {% else %}
          SET_PIN PIN=fan{params.P|int} VALUE=255
        {% endif %}
      {% endif %}
    {% endif %} 

    {% if params.T is defined %}
      {% if (params.T|int) == -2 %}
        {% if params.S is defined %}
          SET_PIN PIN=filterfan VALUE={params.S|int}
        {% else %}
          SET_PIN PIN=filterfan VALUE=255
        {% endif %}
      {% endif %}
    {% endif %}

    {% if params.P is undefined %}
      {% if params.T is undefined %}
        {% if params.S is defined %}
          SET_PIN PIN=partfan VALUE={params.S|int}
        {% else %}
          SET_PIN PIN=partfan VALUE=255
        {% endif %}
      {% endif %}
    {% endif %}
```

2nd Macro is for the "unload filament" functionality
Its not mandatory, but handy to use from the UI:
```
[gcode_macro UNLOAD_FILAMENT]
description: Unloads filament from toolhead
gcode:
  {% set EXTRUDER_TEMP = params.TEMP|default(215)|int %}
  M109 S{EXTRUDER_TEMP}       ; heat up the hotend
  M83                         ; set extruder to relative mode
  G1 E5 F150                 ; extrude a small amount to elimate soften the filament
  G1 E-8 F1800                ; quickly retract a small amount to elimate stringing
  G4 P200                     ; pause for a short amount of time
  G1 E-50 F300                ; retract slowly the rest of the way
  M400                        ; wait for moves to finish
  M117 Unload Complete!
```

3rd Macro is for the "load filament" functionality
Its not mandatory, but handy to use from the UI:
```
[gcode_macro LOAD_FILAMENT]
description: Loads filament to toolhead
gcode:
  {% set EXTRUDER_TEMP = params.TEMP|default(215)|int %}
  M109 S{EXTRUDER_TEMP}       ; heat up the hotend
  M83                         ; set extruder to relative mode
  G1 E5 F120                  ; feed filament
  G1 E5 F300                 ; feed filament
  G1 E40 F600                ; feed filament
  G1 E15 F300                 ; feed filament
  G1 E15 F120                 ; feed filament
  G4 P200                     ; pause for a short amount of time
  G1 E10 F90                  ; feed filament
  M400                        ; wait for moves to finish
  M117 Load Complete!
```

At this point, klipper/mainsail should not give you any errors in the WebUI.<br>
If you see any, fix them please ;) <br>

## #3 Download the program:

Connect to your printer via terminal (eg. PuTTY) to get the files.

Option A (recommended):<br/>
Run the commands below one by one in your terminal:
```
cd ~/
mkdir tmpInstall
cd ~/tmpInstall
git init --initial-branch=main
git remote add origin https://github.com/Phil1988/FreeDi.git
git sparse-checkout init --cone
git sparse-checkout set X3seriesLCD
git pull origin main
cd ~/
mkdir X3seriesLCD
mv -v tmpInstall/X3seriesLCD/* X3seriesLCD
rm -rf tmpInstall
```
Option B:<br/>
Alternatively, you can use the following approach, though it is not recommended as it downloads the entire repository (including large image files) and then deletes unnecessary files afterward. This method works but is slower and uses more disk space during the download and installation process:
```
cd ~/
git clone https://github.com/Phil1988/FreeDi
mv FreeDi/X3seriesLCD .
rm -rf FreeDi
```
## #4 Installing the program:
There are several things to do like:
* installing python3-pip
* installing pyserial
* installing python3-requests
* installing Pillow
* installing dtbo
* change the armbianEnv.txt
* installing wifi
* etc.. 

I wrote an install script so you dont have to do all the work.<br />
Use your favorite terminal (e.g., PuTTY) and run the following commands one by one:

```
cd ~/X3seriesLCD
chmod +x install.sh
./install.sh
```

Please check the terminal output and feedback if you receive any errors or problems (screenshots will help me helping you).<br>
The install script setup an autostart entry for the X3seriesLCD software for your printer. <br>
The screen should work after the next boot, but if you want to manually start it, you can simply...

## #5 Start the program:
Make sure you are still at
```
cd ~/X3seriesLCD
```

Fire it up 🧙‍♂️ 🚀 :
```
python3 start.py
```

If everything works, your screen will show the "home"-page.<br/>
If not. Bye! ;)<br/>
(open a detailed issue report please)


