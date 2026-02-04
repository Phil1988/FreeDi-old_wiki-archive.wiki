# Preserving Printing History

**This section is only for users who want to keep their print history and statistics.**<br>
If it's not important to you, simply skip this step :)

> Thanks @MarkusKgit for big parts of the following guide!

There are 2 ways to back up your printing history:
1. **Manual backup** (recommended)
2. **Moonraker backup script**

---

## Method 1: Manual Backup (Recommended)

This is the recommended approach as it's been reported to work flawlessly.<br>
The manual method is straightforward and reliable.

### Before Installing/Updating FreeDi

**Step 1: Connect to Your Printer**

Power on the printer and connect via SFTP using a client like **WinSCP** or **MobaXterm** (they provide convenient file browsers).

**Step 2: Back Up the Moonraker Database**

Navigate to:
```bash
/home/mks/printer_data/database/
```

Download the file:
```bash
moonraker-sql.db
```

**Step 3: (Optional) Back Up G-code Files**

If you want to preserve all uploaded G-code files, navigate to:
```bash
/home/mks/printer_data/gcodes
```

Download the entire folder to your PC.

---

### After Installing/Updating FreeDi

**Step 1: Stop Moonraker Service**

SSH into the printer and stop the Moonraker service:
```bash
sudo service moonraker stop
```

**Step 2: Restore the Database**

Upload the backed-up `moonraker-sql.db` file back to:
```bash
/home/mks/printer_data/database/
```

Overwrite the existing file if present.

**Step 3: Restart Moonraker Service**

```bash
sudo service moonraker start
```

Your print history and statistics should now be fully restored!

---

## Method 2: Moonraker Backup Script (Alternative)

If you prefer using the official Moonraker backup script, follow this method.<br>
**Note:** I'd love to hear your experience with this approach to confirm it works reliably ;)

### Before Installing/Updating FreeDi

**Step 1: Connect via SSH Terminal**

Power on the printer and connect using an SSH terminal like **PuTTY**.

**Step 2: Run the Backup Script**

Make sure you're in the home directory:
```bash
cd ~
```

Run the Moonraker backup script:
```bash
~/moonraker/scripts/backup-database.sh
```

This creates a compressed archive file like:
```bash
moonraker-db-2026-01-20_14-32-10.tar.gz
```

**Step 3: Download the Backup Archive**

Connect via SFTP client (like **WinSCP** or **MobaXterm**).

Navigate to your home directory (`~/` or `/home/mks/`) and download the `moonraker-db-2026-01-20_14-32-10.tar.gz` file (your filename will have a different timestamp).

**Step 4: (Optional) Back Up G-code Files**

Navigate to:
```bash
/home/mks/printer_data/gcodes
```

Download the entire folder to your PC if you want to preserve all uploaded G-code files.

---

### After Installing/Updating FreeDi

**Step 1: Stop Moonraker Service**

SSH into the printer and stop Moonraker:
```bash
sudo systemctl stop moonraker
```

**Step 2: Upload and Restore the Database**

Upload your backed-up `moonraker-db-2026-01-20_14-32-10.tar.gz` file to:
```bash
/home/mks/
```

Run the restore script:
```bash
~/moonraker/scripts/restore-database.sh ~/moonraker-db-2026-01-20_14-32-10.tar.gz
```

(Replace the filename with your actual backup file name)

**Step 3: Restart Moonraker Service**

```bash
sudo service moonraker start
```

Your print history and statistics should now be fully restored!

---

## Next Steps

Choose your installation path:

- **[Tour #1: Fresh Installation](https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Requirements)** - Starting from stock or want a clean slate (recommended)
- **[Tour #2: Add to Existing Setup](https://github.com/Phil1988/FreeDi/wiki/Tour-%232:-Requirements)** - Already running custom OS, just need FreeDi display functionality

