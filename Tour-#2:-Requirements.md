## This process is not for the beta. For now, you need to follow Tour #1.
This guide can be used as soon as the stable is out.
If you want to use your open system (eg. because your followed FreeQIDI, billkenneys guide or OpenQ1) you can get in touch with me.

---

This section provides the necessary hardware, software, and information to convert the supported printers into a FreeDi printer.<br>
<br>
**Supported printers:**
* X-Smart3
* X-Plus3
* X-Max3
* Q1 Pro
* Plus4

---

## Hardware Requirements
### MicroSD Card

   - **Format:** FAT32
   - **Storage:** Minimum 16MB; maximum 32GB.
   - **Note:** Larger microSD cards may work if you create a partition not exceeding 32GB.

**Attention**: If your microSD cards has a hidden partition, you must format it entirely.<br>
On Windows, I recommend formatting using **SDFormatter **and turn the "**FORMAT SIZE ADJUSTMENT**" option to "**ON**":<br>
<br>
    <p align="center">
      <img src="https://github.com/user-attachments/assets/23cc6649-9aa4-42c8-8dba-78e7244d251d" alt="formatter"> <img src="https://github.com/user-attachments/assets/308cd169-7343-412c-a7b0-f4d7b41ef31a" alt="formatter">
    </p>
<br>

---

## Software Requirements

- **SSH Terminal**: To connect to your printer for the installation process.
   - **Recommendation:** [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for Windows users.

- **SFTP Client** (Optional): Handy or necessary depending on your setup.
   - **Recommendation:** [WinSCP](https://winscp.net/eng/download.php) for Windows users.

---

## Usefull Information

- **Printer IP Address**<br>
  Note: The IP address will change once you flashed the EMMC as its a OS and regognized as a new device
- **Default Login Credentials:**
   - **User:** `mks`
   - **Password:** `makerbase`

## Next:
[Adjusting the printer config](https://github.com/Phil1988/FreeDi/wiki/Tour-%232:-Adjusting-the-printer-config)