## What are we doing now?

Configuring OrcaSlicer for optimal FreeDi integration: FreeDi-specific tweaks, improved thumbnail generation, network upload etc..

> **⚠️ Quick Context:** This takes ~15-20 minutes per printer. Each printer model needs different configuration due to varying stock implementaions of QIDI.

**Jump to your printer model:**
- [Installation](#installation) (required for all models)
- [General settings (applies to all models)](https://github.com/Phil1988/FreeDi/wiki/OrcaSlicer-Setup#general-settings-applies-to-all-models)
- [X-Smart3](#x-smart3)
- [X-Plus3](#x-plus3)
- [X-Max3](#x-max3)
- [Q1 Pro](#q1-pro)
- [Plus4](#plus4)

---

## Installation

### Setup OrcaSlicer

After installing Orca slicer from the [Official releases](https://github.com/SoftFever/OrcaSlicer/releases) (attention there are non official websites), let's start to set it up.<br>

As FreeDi is using the default port 80 (not the custom Qidi port 10088), you need to use this.<br>
<br>

**For Orca Slicer:**
1. Open the "Connection"
2. Enter your **IP**, click **Test** and confim with **OK**.
  ![image](https://github.com/user-attachments/assets/f6875314-8541-4353-add0-9519568f4251)

---

## General settings (applies to all models)

### Show layer count at the display 

This will only work on FreeDi v2.00 and higher.<br>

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

---

## X-Smart3

### Improving thumbnail quality

<br>
Use 150x150px and 48x48px thumbnails:<br>
`150x150/PNG, 48x48/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/63cbf766-2f1c-43a4-94d2-5e573a58a876)
<br>


### Start G-code

```gcode
(G-code to be filled in)
```

### End G-code

```gcode
(G-code to be filled in)
```

---

## X-Plus3

### Improving thumbnail quality

<br>
Use 300x300px and 96x96px thumbnails:<br>
`300x300/PNG, 96x96/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/02feee20-8d18-4180-8afb-ed2be5b3f367)
<br>


### Start G-code

```gcode
(G-code to be filled in)
```

### End G-code

```gcode
(G-code to be filled in)
```



---

## X-Max3
### Improving thumbnail quality

<br>
Use 300x300px and 96x96px thumbnails:<br>
`300x300/PNG, 96x96/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/02feee20-8d18-4180-8afb-ed2be5b3f367)
<br>


### Start G-code

```gcode
(G-code to be filled in)
```

### End G-code

```gcode
(G-code to be filled in)
```


---

## Q1 Pro

### Improving thumbnail quality

<br>
Use 150x150px and 48x48px thumbnails:<br>
`150x150/PNG, 48x48/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/63cbf766-2f1c-43a4-94d2-5e573a58a876)
<br>


### Start G-code

```gcode
(G-code to be filled in)
```

### End G-code

```gcode
(G-code to be filled in)
```


---

## Plus4

### Improving thumbnail quality

<br>
Use 300x300px and 96x96px thumbnails:<br>
`300x300/PNG, 96x96/PNG`<br>
<br>
**For Orca Slicer**:<br>
![image](https://github.com/user-attachments/assets/02feee20-8d18-4180-8afb-ed2be5b3f367)
<br>


### Start G-code

```gcode
(G-code to be filled in)
```

### End G-code

```gcode
(G-code to be filled in)
```

---

**See Also:**
- [Slicer Setup Overview](https://github.com/Phil1988/FreeDi/wiki/Slicer-Setup)
