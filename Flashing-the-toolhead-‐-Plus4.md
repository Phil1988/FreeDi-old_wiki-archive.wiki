For Plus4

... Connect the STlink to the toolhead (soldering required).

## Install katapult
```
git clone https://github.com/Arksine/katapult
cd ~/katapult
```



Building Katapult:,
```
make menuconfig
```
![image](https://github.com/user-attachments/assets/df53d4ff-9e59-46fa-bbf9-46e1b48dffc2)

![image](https://github.com/user-attachments/assets/feb8a721-4a7a-4b70-be62-8e56185bb7e6)
```
make clean
make -j4
```

Flashing katapult (with 500000 baud):
```
sudo service klipper stop
sudo apt install stlink-tools
st-flash write out/katapult.bin 0x8000000
or
st-flash write ~/FreeDi/mainboard_and_toolhead_firmwares/v0.12.0-289/Toolhead_Plus4_katapult.bin 0x8000000
```

Later katapult was created with 250000 baud.
Flashing katapult (with 250000 baud):
```
sudo service klipper stop
sudo apt install stlink-tools
st-flash write out/katapult.bin 0x8000000
or
st-flash write ~/FreeDi/mainboard_and_toolhead_firmwares/v0.13.0-154/Toolhead_Plus4_katapult.bin 0x8000000
```


## Built klipper:
```
cd ~/klipper
make menuconfig
```
![image](https://github.com/user-attachments/assets/70ae5dd5-d04b-46df-910b-2a801232439a)

Klipper 0.13.0-110<br>
![image](https://github.com/user-attachments/assets/0754dd9d-2a3e-49cd-ba3a-8f894565d2a1)

```
make clean
make -j4
```


Flash Klipper:
Double tap the reset button to request katapult to enter bootloader mode.
Then:
```
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -b 500000 -d /dev/ttyS2 -f ~/klipper/out/klipper.bin
or
python3 ~/katapult/scripts/flashtool.py -b 500000 -d /dev/ttyS2 -f ~/FreeDi/mainboard_and_toolhead_firmwares/v0.13.0-1549/Toolhead_Plus4_klipper.bin
```

Since katapult was created with 250000 baud, this might be the correct way:
Then:
```
sudo service klipper stop
python3 ~/katapult/scripts/flashtool.py -b 250000 -d /dev/ttyS2 -f ~/klipper/out/klipper.bin
or
python3 ~/katapult/scripts/flashtool.py -b 250000 -d /dev/ttyS2 -f ~/FreeDi/mainboard_and_toolhead_firmwares/v0.13.0-154/Toolhead_Plus4_klipper.bin
```
