**In most cases a basic backup is totally sufficient and fine.**<br>
However a full image backup never hurts and will help if you want to revert back to the the stock system...<br>
...for whatever insane reason you might have ;)

## Basic backup:
There are two ways to create a basic backup of your printer configuration:


### Method 1: Browser-based backup (beginner friendly)

> [!IMPORTANT]
> Your browser or operating system may block the downloaded files, claiming `*.cfg` might be potentially dangerous.<br>
> So please make sure to have them downloaded properly (and these are by the way NOT dangerous for your PC 😅)

<details>
  <summary>Click here to see the guide</summary>

<br>
Use your favorite browser to access your printer.<br>
For the stock printer use the port 10088: http//YOUR_PRINTER_IP:10088<br>
For non stock printers no port (default 80): http//YOUR_PRINTER_IP


### On Fluidd (eg. for the stock system)
![image](https://github.com/user-attachments/assets/45cec16f-24d1-4a99-8ba5-0dae18e8f21f)
1. Go to Config [1]
2. Right-Click on each file in the list [2]
3. Click download to save each file [3]<br>
4. Save it somewhere, where you can find it later ;)


### On Mainsail
![image](https://github.com/user-attachments/assets/3f13d7f6-9036-4058-b3ec-4753a9ffcacb)
1. Go to Machine [1]
2. Check all the files in the config path [2]
3. Click download to save the zip compressed config [3]
4. Save it somewhere, where you can find it later ;)


</details>

### Method 2: SSH-based backup (recommended if you are familiar with the SSH terminal)

<details>
  <summary>Click here to see the guide</summary>

<br>

This method is faster and less tedious than downloading files individually.

---

### Step 1 — Create a backup archive on the printer

SSH into your printer with the default password `makerbase` (unless changed).  
Then run:

```bash
cd ~
tar czf klipper-config-backup.tar.gz klipper_config
```

You should now have:

```bash
/home/mks/klipper-config-backup.tar.gz
```

Verify the backup:

```bash
ls -lh klipper-config-backup.tar.gz
```

---

### Step 2 — Download it to your computer

Download the file using an SFTP client such as **WinSCP** from:  
`/home/mks/klipper-config-backup.tar.gz`

Alternatively, download via command line:

#### **Windows**

Run these commands **on your Windows PC**, not while logged into the printer via SSH:

Via CMD:
```powershell
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz %USERPROFILE%\\Downloads\\
```

Or in PowerShell:

```powershell
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz $env:USERPROFILE\\Downloads\\
```

**Note for Windows users:**  
Windows 10 (1809+) and Windows 11 include OpenSSH by default.  
If `scp` is missing, install it via:  
**Settings → Apps → Optional Features → Add "OpenSSH Client"**

#### **If you're using Tailscale**

```bash
scp mks@100.x.y.z:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

(Windows users: replace `~/Downloads/` with the Windows path above.)

<br>

#### **If SCP hangs or stalls (legacy mode)**

```bash
scp -O mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

(Windows users: adjust the path accordingly)


#### **Mac/Linux**

```bash
scp mks@PRINTER_IP:/home/mks/klipper-config-backup.tar.gz ~/Downloads/
```

---

### Optional: One-liner that streams directly to your PC

No file is created on the printer — data streams directly to your PC.

#### **Windows (PowerShell)**

Run this **on your Windows PC**, while not ssh connected to the printer:

```powershell
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" | Set-Content -Path "$env:USERPROFILE\\Downloads\\klipper-config-backup.tar.gz" -Encoding Byte
```

#### **Windows (CMD)**

Run this **on your Windows PC**, while not ssh connected to the printer:

```cmd
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" > %USERPROFILE%\\Downloads\\klipper-config-backup.tar.gz
```

#### **Mac/Linux**

```bash
ssh mks@PRINTER_IP "tar czf - -C ~ klipper_config" > ~/Downloads/klipper-config-backup.tar.gz
```

---

### Restore instructions

If you reflash or reinstall, use:

#### **Windows**

Via CMD:
```powershell
scp %USERPROFILE%\Downloads\klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

Or PowerShell:

```powershell
scp $env:USERPROFILE\Downloads\klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

#### **Mac/Linux**

```bash
scp ~/Downloads/klipper-config-backup.tar.gz mks@PRINTER_IP:/home/mks/
ssh mks@PRINTER_IP "tar xzf klipper-config-backup.tar.gz"
```

This will restore the full `klipper_config` directory.

</details>


***
## Full Image Backup (Maximum Protection)

A full image backup captures your entire system - perfect if you want the ability to revert completely to stock firmware.

### Steps:

1. Shutdown the printer and turn off the power via the switch on the back (or pull the plug).
2. Open the cover on the backside to get access to the mainboard.
3. Remove the two screws and detach the EMMC card:<br>
![image](https://github.com/user-attachments/assets/e7214313-a47c-49e1-9447-05c6b37a744a)
4. Use an EMMC card reader to connect it to your PC.
5. Open an imager software like Win32DiskImager and backup the entire EMMC by creating an *.img file:
![image](https://github.com/user-attachments/assets/7fe6c69c-62c4-4fac-b374-b71331954dbb)

## Next Steps

**Optional:** [Preserve your printing history](https://github.com/Phil1988/FreeDi/wiki/Preserving-printing-history) before installing

**Then choose your installation path:**

- **[Tour #1: Fresh Installation](https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Requirements)** - Starting from stock or want a clean slate (recommended)
- **[Tour #2: Add to Existing Setup](https://github.com/Phil1988/FreeDi/wiki/Tour-%232:-Requirements)** - Already running custom OS, just need FreeDi display functionality
