

This section provides the necessary hardware, software, and information to convert your stock X-3 series printer into a FreeDi printer.

---

## Hardware Requirements



### 1. Storage for the Operating System (OS) and Software
   You have several options:

   - **Option A (recommended):** Use the original EMMC flash with a Makerbase MKS EMMC Adapter 1.0  
     ![image](https://github.com/user-attachments/assets/1229d4c9-ee60-4561-b6e2-46c95ee71b79) ![image](https://github.com/user-attachments/assets/2a131112-c075-4fc6-af86-2ed1f4403d98)

   - **Option B (recommended):** Use the original EMMC flash with a Makerbase MKS EMMC-ADAPTER V2 USB 3.0 Reader  
     ![image](https://github.com/user-attachments/assets/4f3be103-775f-4581-8315-b00d71ca52a1)

   - **Option C:** Use a standard USB flash drive.
<br> While slower than an EMMC, it is a simpler option for getting your hands on this project because you might have a spare one already.
     <br>*Recommendation:* For long-term use, an EMMC flash drive is advised.

   - **Optional:** If you want more storage, you may consider purchasing a new EMMC memory card with a reader as kit (e.g., 32GB instead of 8GB).

### 2. Wired connection

Unfortunately your printer needs to have a (wired) ethernet connection during the frist installation process.
After flashing the OS, the wifi dongle loses your wifi login data and you will not be able to connect to it wirelessly.
You can connect to the wifi via my display firmware, but only if klipper doesnt throw any errors - and this is the problem:
My prebuilt image can't know your unique hardware IDs and klipper will throw errors.
When the installation / first configuration ist completed, you can use wifi only with no issues.
With the latest firmware (>=v1.20) there are even Moonraker update mangager based OTA updates availible :)


### Optional (only if you want to install old versions before v1.20): MicroSD Card
   - **Format:** FAT32
   - **Storage:** Minimum 16MB; maximum 32GB.
   - **Note:** Larger microSD cards may work if you create a partition not exceeding 32GB.

---

## Software Requirements

- **SSH Terminal**: To connect to your printer for the installation process.
   - **Recommendation:** [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for Windows users.

- **Image Writing Tool**: Required to write images to USB/EMMC.
   - **Recommended:** [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) or [balenaEtcher](https://etcher.balena.io/).

- **SFTP Client**: Handy or necessary depending on your setup.
   - **Recommendation:** [WinSCP](https://winscp.net/eng/download.php) for Windows users.

---

## Required Information

- **Printer IP Address:** You'll need the IP address of your printer to connect via SSH.
- **Default Login Credentials:**
   - **User:** `mks`
   - **Password:** `makerbase`
