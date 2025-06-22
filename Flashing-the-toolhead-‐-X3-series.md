## #3 You are a hardliner and want to compile it on your own?
<details>
  <summary>Yessir, I want it the hard way!</summary>
  
## Compiling the toolhead firmware
Run:

````
cd ~/klipper
make menuconfig
````
set it according to this:<br/>
| Klipper Version    | Screenshot |
|--------------------|------------|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/6cb80ed7-7735-4889-8396-c70b4c294c5f) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/4a97de22-1745-4921-95bc-3c7fa7f59d31) |



save with q<br/>
<br/>
Run:

````
make clean
make -j4
````

### Flashing the tool head
Bring the toolhead into "RP2 Boot" mode (check the easy section how to do that).<br/>
Check the partition with lsblk - in my case "sda1".<br/>
Run the following command adjusted to the partition you found.

````
sudo cp ~/klipper/out/klipper.uf2 /dev/sda1
````

## Compiling the mainboard mcu firmware
Run:

````
cd ~/klipper
make menuconfig
````
set it according to this:<br/>

| Klipper Version    | Screenshot |
|--------------------|------------|
| v0.12.0-289 | ![image](https://github.com/user-attachments/assets/142b1897-958f-4ccd-9d8c-c791de0ca6e2) |
| v0.13.0-69 | ![image](https://github.com/user-attachments/assets/c84736c7-e001-47bc-b39e-da6f12cd0d03) |

<br/>


save with q<br/>
<br/>
Run:

````
make clean
make -j4
````
This will generate a **„klipper.bin“** file in the /home/mks/klipper/out/ folder.<br/>
Use your favourite program to get this file onto your computer (I am using WinSCP).<br/>
Rename it to „X_4.bin“ and flash it like in the easy section.<br/>

</details>

