For Q1 Pro

... 

Install katapult
```
git clone https://github.com/Arksine/katapult
cd ~/katapult
```



Building Katapult:,
```
make menuconfig
```
![image](https://github.com/user-attachments/assets/3c49b25c-27a7-4f06-830a-b6ef60d0fe22)
```
make clean
make -j4
```

Flashing katapult:
```
sudo apt install stlink-tools
sudo cp ~/katapult/out/katapult.uf2 /dev/sda1
or
sudo cp ~/FreeDi/mainboard_and_toolhead_firmwares/v0.12.0-458/Toolhead_Q1_katapult.uf2 /dev/sda1
```


Built klipper:
```
cd ~/klipper
make menuconfig
```
![image](https://github.com/user-attachments/assets/a663ed0b-d906-4386-b179-bdb06b112930)

Klipper 0.13.0-110<br>
![image](https://github.com/user-attachments/assets/c2073816-1923-4c05-b2f2-d278e677c9b2)


```
make clean
make -j4
```


Flash Klipper:
```
sudo systemctl stop klipper
python3 ~/katapult/scripts/flashtool.py -d /dev/ttyS2 -f ~/klipper/out/klipper.bin
or
python3 ~/katapult/scripts/flashtool.py -d /dev/ttyS2 -f ~/FreeDi/mainboard_and_toolhead_firmwares/v0.12.0-289/Toolhead_Q1_klipper.bin
```

