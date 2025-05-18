

This section provides the necessary hardware, software, and information to convert your stock X-3 series printer into a FreeDi printer.

---

## Hardware Requirements
### MicroSD Card
Only needed for for FreeDi v1.30 and lower.<br>
For FreeDi v1.40 and later, the "klipper auto flasher" (KAF) can be used to flash the MCU on the mainboard via software.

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

## Required Information

- **Printer IP Address:** You'll need the IP address of your printer to connect via SSH. <br>
  Note: The IP address will change once you flashed the EMMC as its a OS and regognized as a new device
- **Default Login Credentials:**
   - **User:** `mks`
   - **Password:** `makerbase`

## Next:
[Why a backup is important!](https://github.com/Phil1988/FreeDi/wiki/Why-creating-a-backup-is-important)