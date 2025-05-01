This is for you to lookup common commands for testing :)


Starting FreeDi manually with debug option:<br>
This is of **high value** when you find an issue/bug - so I can find it more easily.<br>
To make this work, the FreeDi.service must be stoped first (see below hot to):
```
cd ~/FreeDi/FreeDiLCD && sudo ~/klippy-env/bin/python3 start.py -debug
```

Starting FreeDi manually and force it to flash the screen with the latest firmware (in case I fixed a bug and resend you a new firmware):
```
cd ~/FreeDi/FreeDiLCD && sudo ~/klippy-env/bin/python3 start.py -debug -force_flash
```


Enable FreeDi.service (auto start):
```
sudo systemctl enable FreeDi.service
sudo systemctl daemon-reload
```

Disable FreeDi.service (auto start):
```
sudo systemctl disable FreeDi.service
sudo systemctl daemon-reload
```

Check/stop/start/restart the service:
```
sudo systemctl status FreeDi.service
sudo systemctl stop FreeDi.service
sudo systemctl start FreeDi.service
sudo systemctl restart FreeDi.service
```

Checking the journal / for the last 50 messages:
```
journalctl -u FreeDi.service
journalctl -u FreeDi.service -n 50
```