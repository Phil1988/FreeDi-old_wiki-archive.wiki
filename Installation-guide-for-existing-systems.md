This is not yet released. Use the old guide meanwhile.
<details>
  <summary>Dont do it!</summary>

This is a step by step guide how to enable the stock screen if you are already on **mainline Klipper** with a recent armbian system.<br/>
If you dont know, I have a [guide](https://github.com/Phil1988/FreeQIDI) how to do that on your own.<br/>
If you have a stock Qidi operating system, please head over to the [Installation guide for fresh systems](https://github.com/Phil1988/FreeDi/wiki/Installation-guide-for-fresh-systems-(latest)).

## #1: Prepare your printer configuration:
We need to change your printer.cfg a bit, so that the screen software can find the right parameters from the moonraker API.
I recommend backing up your klipper config.
Make sure you have these sections (or rename existing) and they are correctly configured in ypir printer.cfg (or the included files):

```
[extruder]              -   (obvious... shouldnt need to change)
[heater_bed]            -   (obvious... shouldnt need to change)
[heater_generic chamber]    (only for X-Plus3, X-Max3 and Plus4 owners)
[output_pin partfan]
[output_pin sidefan]        (only for X-Plus3, X-Max3 and Plus4 owners)
[output_pin filterfan]
[output_pin caselight]
[filament_switch_sensor filament]
```

You will need to setup 3 macros:
First macro is to rename the fans and mandatory:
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
Its not mandatory, but handy to use these macros from the UI:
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

## #3 Installing FreeDi:


Connect to your printer via terminal (eg. PuTTY) to get the files.
Run the commands below one by one in your terminal:

### Download this project and set permissions:<br/>
```
git clone --filter=blob:none --sparse https://github.com/Phil1988/FreeDi FreeDi
cd FreeDi/
chmod +x install.sh
```
Install FreeDi:
```
./install.sh
```
This will install everything for you.
It will also start a firmware update automatically for your screen.

Please check the terminal output and feedback if you receive any errors or problems (screenshots will help me helping you).<br>
The install script setup an autostart entry for the X3seriesLCD software for your printer. <br>
The screen should work after the next boot, but if you want to manually start it, you can simply...

## #4 Enjoy it!

If everything works, your screen will show the "home"-page.<br/>
If not. Bye! ;)<br/>
(open a detailed issue report please)

</details>

