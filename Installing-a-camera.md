# Installing a Camera

Adding a camera to your FreeDi setup enables remote monitoring, timelapses, and easier troubleshooting through visual inspection.

> **⚠️ Quick Context:** FreeDi comes with Crowsnest pre-installed. This guide covers hardware connection and configuration. If you're using a custom OS instead of FreeDi, you'll need to install Crowsnest separately using KIAUH first.

---

## What are we doing now?

You'll connect a USB camera to your printer and configure it for live streaming in Mainsail. The camera feed helps monitor prints remotely and is required for timelapse functionality.

**Time required:** ~10-15 minutes

---

## Prerequisites

- FreeDi v2.x installed (includes Crowsnest pre-installed) OR custom OS with SSH access
- Compatible USB webcam:
  - Logitech C270, C920, C922 (recommended and tested)
  - Most UVC-compatible webcams
  - Raspberry Pi Camera Modules (with ribbon cable)

---

## Hardware Installation

### Connect Your Camera

1. Power off your printer completely
2. Connect the USB camera to one of the available USB ports
3. Mount the camera with a clear view of the print bed:
   - Consider printing a camera mount from Printables or Thingiverse
   - Ensure cables don't interfere with moving parts
   - Position for both nozzle and bed visibility
4. Power on the printer

### Verify Camera Detection

Check if your camera is detected via SSH:

```bash
ls /dev/v4l/by-id/
```

You should see an entry like `usb-Sunplus_IT_Co_FHD_Camera-video-index0` (or similar depending on your camera model).

---

## Installing Crowsnest with KIAUH (Custom OS Only)

> **⚠️ Note:** FreeDi image users can skip this section - Crowsnest is already pre-installed. This is only for users running custom OS installations.

### 1. Install Crowsnest using KIAUH

First, start KIAUH (Klipper Installation And Update Helper).

1. Open the SSH terminal and connect to your printer
2. Run the following command to open KIAUH:

```bash
cd ~ && ./kiauh/kiauh.sh
```

3. (Optional) In KIAUH you can update if you are asked to by entering "y" **and then redo step 2**:

![image](https://github.com/user-attachments/assets/de4cccbd-7bba-419d-974a-2578e7538e9a)

4. I do not recommend using KIAUH v6 yet, as it is in alpha state, so enter "2" (No):

![image](https://github.com/user-attachments/assets/7f6c578f-3b0f-4de9-af5d-6429096567bf)

5. Enter "1" for installing and enter the user password:

![image](https://github.com/user-attachments/assets/aa4b77d8-d36a-4ab0-8bbc-b43f2b15a6a5)

6. Enter "14" to install crowsnest:

![image](https://github.com/user-attachments/assets/c765dcab-845e-4190-948b-58caa81c7e01)

This will automatically download and install Crowsnest, which is responsible for managing the camera stream.

---

## Configure Crowsnest

Now that Crowsnest is installed (or pre-installed with FreeDi), you'll need to configure it to use your camera.

1. Go to Mainsail and open the `crowsnest.conf` in your **MACHINE** section
2. Edit the configuration file by adding the camera settings:
   - Replace **device** with the correct path of your camera (e.g., `/dev/v4l/by-id/usb-Sunplus_IT_Co_FHD_Camera-video-index0`)
   - Adjust the **resolution** and **max_fps** values to match your camera's capabilities
   - A little try & error will help finding the best resolution and aspect ratio for your taste

Here's an example configuration:

```ini
[crowsnest]
log_path: /home/mks/printer_data/logs/crowsnest.log
log_level: verbose                      # Valid Options are quiet/verbose/debug
delete_log: true                        # Deletes log on every restart, if set to true
no_proxy: false                         # Set to true if no proxy is required

[cam 1]
mode: ustreamer                         # ustreamer provides mjpg and snapshots. (Works with all devices)
                                        # camera-streamer is for RPi + Raspi OS based cameras only.
enable_rtsp: false                      # Enable rtsp server (only if camera-streamer is used)
rtsp_port: 8554                         # Port for RTSP streaming
port: 8080                              # HTTP/MJPG stream/snapshot port

# Example for a Sunplus webcam:
device: /dev/v4l/by-id/usb-Sunplus_IT_Co_FHD_Camera-video-index0
resolution: 800x600
max_fps: 5
```


> [!TIP]
> For the best results, I recommend checking the crowsnest.log for the supported resolutions and testing each one.
> You want to find the lowest resolution, that has the best field of view (see the most) and with the best quality.
> Lower resolution is prefered to decrease the USB load.


3. Click **save and restart** on the top

---

## Add Camera to Mainsail (Optional)

If you setup everything correctly and can't see the camera picture, you may need to manually add it to Mainsail.

1. Open the Mainsail settings:

![image](https://github.com/user-attachments/assets/360bd45c-f574-444f-8829-acece48df2f0)

2. Scroll down to **WEBCAMS** and click on **ADD WEBCAM**:

![image](https://github.com/user-attachments/assets/598e04a3-a7f6-4d46-9695-45367338df8b)

3. Configure the webcam settings with your camera's URL (usually `http://your-printer-ip:8080/webcam/?action=stream`)

---

## Multiple Cameras

To add a second camera:

1. Edit `crowsnest.conf` in Mainsail
2. Duplicate the `[cam 1]` section
3. Rename to `[cam 2]` and change:
   - `port: 8081` (each camera needs a unique port)
   - `device:` to your second camera's device path
4. Save and restart Crowsnest
5. Add the second camera in Mainsail settings using port 8081

---

## Troubleshooting

**No video stream appears:**
- Check if the camera is detected: `ls /dev/v4l/by-id/`
- Verify `device` path in `crowsnest.conf` matches detected device
- Check if Crowsnest service is running: On Mainsail on the top right "Power" Menu -> under "Services"
- Try a different USB port

**Poor video quality or lag:**
- Lower resolution in `crowsnest.conf` (try 640x480 or 800x600)
- Reduce `max_fps` to 5 or 10
- Check network connection strength (Wi-Fi vs. Ethernet)

**Camera worked, then stopped after reboot:**
- Device path may have changed (especially with multiple USB devices)
- Run `ls /dev/v4l/by-id/` to find the current device
- Update `crowsnest.conf` if needed

**Permission errors:**
- Camera device needs proper permissions
- Run via SSH: `sudo usermod -a -G video $USER`
- Reboot after changing permissions

**Crowsnest service not found:**
- Follow the "Installing Crowsnest with KIAUH" section above
- FreeDi users: Crowsnest should be pre-installed; check **Machine → System**

---

## Next Steps

Now that your camera is set up, you can:

- **Enable timelapses:** Follow the [Time Lapse guide](https://github.com/Phil1988/FreeDi/wiki/Enabling-time-lapse) to install and configure timelapse recording
- **Configure slicer for timelapses:** See [Slicer Setup](https://github.com/Phil1988/FreeDi/wiki/Slicer-Setup) to learn how to add G-code commands that trigger timelapse photos at each layer change

---

**See Also:**
- [Enabling Time Lapse](https://github.com/Phil1988/FreeDi/wiki/Enabling-time-lapse)
- [Slicer Setup](https://github.com/Phil1988/FreeDi/wiki/Slicer-Setup)
- [Troubleshooting](https://github.com/Phil1988/FreeDi/wiki/Troubleshooting)
- [SSH Command Reference](https://github.com/Phil1988/FreeDi/wiki/SSH-Command-Reference)
