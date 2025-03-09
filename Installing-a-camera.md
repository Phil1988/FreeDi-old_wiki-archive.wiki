## Installing the c amera with KIAUH and CrownsNest

This guide will help you install and configure a camera using KIAUH for installation and CrownsNest for camera streaming.

## 1. Install CrownsNest using KIAUH

First, start the preinstalled KIAUH.

1. Open the ssh terminal and connect to your printer.
2. Run the following command to open KIAUH:
`cd ~ && ./kiauh/kiauh.sh`
3. (Optional) In KIAUH you can update if you are asked to by entering "y" **and then redo step 2.**:<br>
![image](https://github.com/user-attachments/assets/de4cccbd-7bba-419d-974a-2578e7538e9a)

4. I do not recommend using KIAUH v6 yet, as it is in alpha state, so enter "2" (No):<br>
![image](https://github.com/user-attachments/assets/7f6c578f-3b0f-4de9-af5d-6429096567bf)

5. Enter "1" for installing and enter the user password:<br>
![image](https://github.com/user-attachments/assets/aa4b77d8-d36a-4ab0-8bbc-b43f2b15a6a5)

6. Enter "14" to install crowsnest:<br>
![image](https://github.com/user-attachments/assets/c765dcab-845e-4190-948b-58caa81c7e01)

This will automatically download and install CrownsNest, which is responsible for managing the camera stream.

## 2. Connect Your Camera

Make sure your camera is connected. The camera can be a USB webcam or any compatible device.

1. Check if your camera is detected by running:<br>
   `ls /dev/v4l/by-id/`

2. You should see an entry like `usb-Sunplus_IT_Co_FHD_Camera-video-index0` (or a similar name depending on your camera model).

## 3. Configure crownsnest

Now that crownsnest is installed, you'll need to configure it to use your camera.

1. Go to Mainsail and open the `crowsnest.conf` in your MACHINE section.

2. Edit the configuration file by adding the camera settings.<br>
   Replace **device** with the correct path of your camera (e.g., /dev/v4l/by-id/usb-Sunplus_IT_Co_FHD_Camera-video-index0).<br>
   Adjust the **resolution** and **max_fps** values to match your camera's capabilities.<br>
   A little try&error will help finding the best resolution and aspect ratio for your taste.<br><br>

   Here's an example configuration:

   ```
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

3. Click **save and restart** on the top.

## 4. (Optional) Add the camera to mainsail

If you setup everything correct and cant see the camera picture, open the Mainsail settings<br>
![image](https://github.com/user-attachments/assets/360bd45c-f574-444f-8829-acece48df2f0)

scroll down to WEBCAMS and click on ADD WEBCAM<br>
![image](https://github.com/user-attachments/assets/598e04a3-a7f6-4d46-9695-45367338df8b)

