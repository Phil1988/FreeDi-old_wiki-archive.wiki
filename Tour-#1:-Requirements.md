

This section provides the necessary hardware, software, and information to convert the supported printers into a FreeDi printer.<br>
<br>
**Supported printers:**
* X-Smart3
* X-Plus3
* X-Max3
* Q1 Pro
* Plus4

> [!NOTE]
> This page uses affiliate links.<br>
> There are cheaper options to buy, but there is a demand to find the products better.<br>
> If you buy via those links I get a small amount (~3%) with no extra costs for you.

---

## Hardware Requirements

### 1. Storage for the Operating System (OS) and Software
   You have several options:

   - **Option A:** Use the original EMMC flash with a Makerbase MKS EMMC Adapter 1.0  
     ![image](https://github.com/user-attachments/assets/1229d4c9-ee60-4561-b6e2-46c95ee71b79) ![image](https://github.com/user-attachments/assets/2a131112-c075-4fc6-af86-2ed1f4403d98)

   - **Option B:** Use the original EMMC flash with a [Makerbase MKS EMMC-ADAPTER V2 USB 3.0 Reader](https://amzn.to/4qocZed)  
     ![image](https://github.com/user-attachments/assets/4f3be103-775f-4581-8315-b00d71ca52a1)<br>

   - **Option C:** Use a standard USB flash drive.
<br> Attention! This is not working for every user, see [FreeDi not booting from USB stick](https://github.com/Phil1988/FreeDi/issues/41)
<br> The reason is the preinstalled uboot on the systems EMMC. Some are open for this and later Qidi systems seems to be closed.
<br> While slower than an EMMC, it is a simpler option for getting your hands on this project because you might have a spare one already.
     <br>*Recommendation:* For long-term use, an EMMC flash drive is advised.

   - **Optional but recommended:** If you want more storage, you may consider purchasing a new EMMC memory card with a reader as kit (e.g., 32GB instead of 8GB). If you buy a 32GB EMMC directly from Qidi, they will ship a free EMMC reader (see the one listed in "Option A").<br>
   Or you can buy [this Kit](https://amzn.to/3O8FWNJ)

### 2. MicroSD Card
   - **Format:** FAT32
   - **Storage:** Minimum 16MB; maximum 32GB.
   - **Note:** Larger microSD cards may work if you create a partition not exceeding 32GB.

As its hard to source small storage microSD cards in 2026 for some areas, users have reported, that a [Samsung Evo select (2024) with 128GB](https://amzn.to/3Zspr1w) works flawless.


**Attention**: If your microSD cards has a hidden partition, you must format it entirely.<br>
On Windows, I recommend formatting using **SDFormatter **:<br>
<br>
    <p align="center">
      <img src="https://github.com/user-attachments/assets/23cc6649-9aa4-42c8-8dba-78e7244d251d" alt="formatter"> <img src="https://github.com/user-attachments/assets/308cd169-7343-412c-a7b0-f4d7b41ef31a" alt="formatter"><br>
      SDFormatter 4: Make sure to turn the "**FORMAT SIZE ADJUSTMENT**" option to "**ON**"
    </p>
<br>
    <p align="center">
      <img width="412" height="434" alt="image" src="https://github.com/user-attachments/assets/edfffdef-4cb3-484b-9b09-5d2c74761536" /><br>
      SDFormatter 5
    </p>
<br>




### Q1 Pro only

<table>
    <tr>
        <td>Additional hardware required</td>
        <td>Image</td>
    </tr>
    <tr>
        <td>
          USB breakout cable <br><br><br>
            <blockquote>
                <strong>⚠️ IMPORTANT:</strong> <br>
                Please note, that you need a <em>basic</em> USB breakout cable.<br>
                <strong>Do NOT use a USB UART cable.</strong>
            </blockquote>
        </td>
        <td><img src="https://github.com/user-attachments/assets/82232ac5-9e77-4577-b439-0efc02e4ad47" alt="USB Breakout Cable"></td>
    </tr>
    <tr>
        <td>OR a combination of an <a href="https://amzn.to/4aFp5uG">USB breakout cable</a> and male <a href="https://amzn.to/4tr7vSB">jumper wires</a><br><br><br>
            <blockquote>
                <strong>⚠️ IMPORTANT:</strong> <br>
                Please note, that you need a <em>basic</em> USB breakout cable.<br>
                <strong>Do NOT use a USB UART cable.</strong>
            </blockquote>
        </td>
        <td><img src="https://github.com/user-attachments/assets/74254717-f968-44a8-83ed-c621af713db4" alt="USB Breakout and Jumper Wires"></td>
    </tr>
    <tr>
        <td>A Cable tie</td>
        <td><img src="https://github.com/user-attachments/assets/592d7c43-9eaa-4823-b355-977059127764" alt="Cable tie"></td>
    </tr>
</table>

                                                           

### Plus4 only
<table>
    <tr>
        <td>Additional hardware required</td>
        <td>Image</td>
    </tr>
    <tr>
        <td><a href="https://amzn.to/3ZoAbhl">ST-Link V2 programmer</a></td>
        <td><img src="https://github.com/user-attachments/assets/6e746479-5f31-465c-99f1-8d777ef1a58e" alt="USB Breakout Cable"></td>
    </tr>
    <tr>
        <td>8 pieces male to female <a href="https://amzn.to/4tr7vSB">jumper wires</a> (20cm) </td>
        <td><img src="https://github.com/user-attachments/assets/11fc4609-409d-4041-a927-ff5fd5566361" alt="Jumper Wires"></td>
    </tr>
    <tr>
        <td>A Cable tie</td>
        <td><img src="https://github.com/user-attachments/assets/592d7c43-9eaa-4823-b355-977059127764" alt="Cable tie"></td>
    </tr>
</table>




---

## Software Requirements

- **SSH Terminal**: To connect to your printer for the installation process.
   - **Recommendation:** [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for Windows users.

- **Image Writing Tool**: Required to write images to USB/EMMC.
   - **Recommended:** [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) or [balenaEtcher](https://etcher.balena.io/).

- **SFTP Client** (Optional): Handy or necessary depending on your setup.
   - **Recommendation:** [WinSCP](https://winscp.net/eng/download.php) for Windows users.

---

## Usefull Information

- **Printer IP Address**<br>
  Note: The IP address will change once you flashed the EMMC as its a OS and regognized as a new device
- **Default Login Credentials:**
   - **User:** `mks`
   - **Password:** `makerbase`

## Next Chapter:
[Installing FreeDi](https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Installing-FreeDi)