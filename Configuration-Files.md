# Understanding Configuration Files

FreeDi uses multiple configuration files to control your printer's hardware, automation, and display behavior. This guide explains what's FreeDi-specific and what's standard Klipper.

> **⚠️ Quick Context:** Configuration files are read at service startup. After editing and saving, you must restart the appropriate service for changes to take effect.

---

## FreeDi-Specific: freedi.cfg

**What it controls:** FreeDi display behavior, interface preferences, temperature presets, and home screen buttons.

**Location:** `/home/mks/printer_data/config/freedi.cfg`

**Key difference:** Changes to freedi.cfg require **FreeDi service restart**, NOT Klipper restart.

### How to Apply Changes

**Via Mainsail:**
1. Edit and save freedi.cfg
2. Click **Power** button (top-right)
3. Find **FreeDi** under Service Control
4. Click restart icon
<img width="372" height="395" alt="image" src="https://github.com/user-attachments/assets/aad8fa7c-8179-444c-beae-8742e3a492c4" />


**Via SSH:**
```
sudo systemctl restart FreeDi.service
```


> **💡 Note:** Restarting FreeDi doesn't interrupt running prints – it only reloads the display.

**What's inside:**
- Basic setup parameters, needed for Display functionality
- User customizable preferences like:
  - Display settings (brightness, sleep/dim timing, case light sync)
  - Quick-toggle temperature defaults
  - Movement and extrusion step presets
  - Home screen preset button names and their macro assignments

**When to edit:** Correcting the basic display setup, customizing display behavior, adjusting temperature presets, personalizing workflow shortcuts etc..

**Detailed guide:** [Customizing freedi.cfg](https://github.com/Phil1988/FreeDi/wiki/Customizing-freedi.cfg)

---

## Standard Klipper Configuration Files

FreeDi is built on Klipper firmware. These files follow standard Klipper conventions:

### `printer.cfg` – Hardware Configuration

**What it controls:** All physical hardware settings.

**Contents:** Stepper motors, sensors (endstops, thermistors, probes), heating elements, bed size, speed/acceleration limits, pin assignments.

**When to edit:** Adding hardware, adjusting motion settings, fine-tuning your setup.

**Apply changes:** Save & Restart (Klipper) button in Mainsail

---

### `macros.cfg` – Automation Sequences

**What it controls:** G-code macros for automated routines.

**Contents:** Print start/end sequences, filament changes, calibration routines, custom commands.

**When to edit:** Customizing print routines, adding automation, creating workflow shortcuts.

**Apply changes:** Save & Restart (Klipper) button in Mainsail

**Why separate from printer.cfg?** FreeDi splits hardware (printer.cfg) from automation (macros.cfg) for easier updates and better organization. Klipper reads both as one configuration.

---

### `moonraker.conf` – Web Interface Backend

**What it controls:** Powers Mainsail/Fluidd, manages updates, API access, power controls.

**When to edit:** Rarely needed – pre-configured for FreeDi. Useful when adding power devices or remote access.

**Apply changes:** Power menu → Restart Moonraker

**Reference:** [moonraker.conf on GitHub](https://github.com/Phil1988/FreeDi/blob/master/config_section/generic/moonraker.conf)

---

### `crowsnest.conf` – Camera Settings

**What it controls:** Camera configuration for print monitoring.

**When to edit:** Installing or adjusting a camera.

**Apply changes:** Power menu → Restart Crowsnest

**References:** 
- [crowsnest.conf on GitHub](https://github.com/Phil1988/FreeDi/blob/master/config_section/generic/crowsnest.conf)
- [Installing a camera](https://github.com/Phil1988/FreeDi/wiki/Installing-a-camera)

---

## Quick Reference: Which Restart?

| File Changed | Restart Method |
|--------------|----------------|
| **freedi.cfg** | **Power → Restart FreeDi** |
| printer.cfg | Save & Restart (Klipper) |
| macros.cfg | Save & Restart (Klipper) |
| moonraker.conf | Power → Restart Moonraker |
| crowsnest.conf | Power → Restart Crowsnest |

---

## Model-Specific Configurations

FreeDi maintains optimized configurations for each printer model in [`config_section/`](https://github.com/Phil1988/FreeDi/tree/master/config_section):

**Model folders:**
- [X-Smart3](https://github.com/Phil1988/FreeDi/tree/master/config_section/X-Smart3) – printer.cfg + macros.cfg
- [X-Plus3](https://github.com/Phil1988/FreeDi/tree/master/config_section/X-Plus3) – printer.cfg + macros.cfg
- [X-Max3](https://github.com/Phil1988/FreeDi/tree/master/config_section/X-Max3) – printer.cfg + macros.cfg
- [Q1 Pro](https://github.com/Phil1988/FreeDi/tree/master/config_section/Q1_Pro) – printer.cfg + macros.cfg
- [Plus4](https://github.com/Phil1988/FreeDi/tree/master/config_section/Plus4) – printer.cfg + macros.cfg

**Generic folder:**
- [generic](https://github.com/Phil1988/FreeDi/tree/master/config_section/generic) – freedi.cfg, moonraker.conf, crowsnest.conf (work across all models)

**Template folder:**
- [generic](https://github.com/Phil1988/FreeDi/tree/master/config_section/template) – For reference if you want to create your own.
---

## Configuration File Locations

All files are in: `/home/mks/printer_data/config/`

**Access via:**
- Mainsail/Fluidd: Machine tab → Config files
- SSH: `cd ~/printer_data/config`

---

## Backup Before Major Changes

**Quick backup in Mainsail:**
1. Machine tab → Find file
2. Three-dot menu → Download
3. Save locally with date (e.g., `printer.cfg.2026-01-08`)

---

## For Beginners: Understanding Configuration Basics

<details>
<summary><b>Click to expand: How configuration files work</b></summary>

### Why Configuration Files?

FreeDi uses Klipper firmware, which stores settings in text files instead of compiled firmware. This makes customization easier – edit a file instead of recompiling code.

**Key concept:** Configuration files are read when a service starts. Changing a file doesn't do anything until you restart the service that uses it.

**The process:**
1. Edit file
2. Save file
3. **Restart service** ← This is when changes actually happen
4. Service reads updated file

### Configuration Syntax

Klipper uses simple INI-style format:
```
[section_name]
parameter: value
another_parameter: value

# This is a comment
[another_section]
yet_another_parameter: value
```

**Format rules:**
- Section names in `[square brackets]`
- Parameters use `:` (colon), not `=`
- Comments start with `#`
- Values are case-sensitive

**More details:** [Klipper Configuration Reference](https://www.klipper3d.org/Config_Reference.html)

</details>

---

**Next Step:** [Customizing freedi.cfg](https://github.com/Phil1988/FreeDi/wiki/Customizing-freedi.cfg)

**See Also:**

