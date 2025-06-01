## This process is not for the beta. For now, you need to follow Tour #1.
This guide can be used as soon as the stable is out.
If you want to use your open system (eg. because your followed FreeQIDI, billkenneys guide or OpenQ1) you can get in touch with me.

---

##  Installing FreeDi:


Connect to your printer via ssh (eg. PuTTY) to get the files.
Run the commands below one by one in your terminal:

### Download this project and install FreeDi:<br/>
```
cd ~ && git clone https://github.com/Phil1988/FreeDi ~/FreeDi && cd ~/FreeDi && ./install.sh
```

This will install everything for you.
It will also start a firmware update automatically for your screen.

Please check the terminal output and feedback if you receive any errors or problems (screenshots will help me helping you).<br>
The install script will setup an autostart entry for the X3seriesLCD software for your printer. <br>
The screen should work after the next boot, but if you want to manually start it, you can simply...

## #4 Enjoy it!

If everything works, your screen will show the "home"-page.<br/>
If not. Bye! ;)<br/>
(open a detailed issue report please)