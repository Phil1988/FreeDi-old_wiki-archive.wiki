This section is only for users who wants to keep their print history/statisics. <br>
If its not important for you, simply skip this step :)

> Thanks @MarkusKgit for big parts of the following guide!

There are 2 ways of how to backup this:
1. Manual backup (recommended)
2. Backup script

---

### Manual backup
This is the recommended way as I have no experience with either one and this was reported to work flawless ;)

1. Power on the printer

2. Connect via SSH<br>
Use a SFTP cilent like WinSCP or MobaXTerm (they provide a convenient file browser) to connect to the printer via SSH.

3. Back up the Moonraker print history database
Navigate to:
```
/home/mks/printer_data/database/
```

Download the file:
```
moonraker-sql.db
```

4. (Optional) Back up your G-code files
Navigate to:
```
/home/mks/printer_data/gcodes
```
Download the entire folder to your PC if you want to preserve all uploaded G-code files.

--- 
### After Installing/Updating FreeDi

1. SSH into the printer

2. Stop the Moonraker service
```
sudo service moonraker stop
```

3. Restore the Moonraker database
Upload the backed-up `moonraker-sql.db` back to:
```
/home/mks/printer_data/database/
```
(Overwrite the existing file if present.)

4.Restart the Moonraker service
```
sudo service moonraker start
```

---

## Backup using the moonraker script
If you want to backup your print history using the official moonraker script, this is your way.<br>
I would love to hear your experience after going this route just to confirm if it works or not ;)

### Before Installing/Updating FreeDi

1. Power on the printer

2. Connect via SSH terminal <br>
Use a SSH terminal liky Putty to connect to the printer.

3. Back up the Moonraker print history database
Make sure you are at the home directory:
```
cd ~
```

Use the moonraker script to perform the backup
```
~/moonraker/scripts/backup-database.sh
```

You will get a compressed file archive like this:
`moonraker-db-2026-01-20_14-32-10.tar.gz`

Connect via SFTP Client<br>
Use a SFTP cilent like WinSCP or MobaXTerm (they provide a convenient file browser) to connect to the printer via SSH.

Navigate to your home (`~/` or `/home/mks/`) directory and download the `moonraker-db-2026-01-20_14-32-10.tar.gz` (example name) file.

4. (Optional) Back up your G-code files
Navigate to:
```
/home/mks/printer_data/gcodes
```
Download the entire folder to your PC if you want to preserve all uploaded G-code files.

### After Installing/Updating FreeDi
1. SSH into the printer

2. Stop the Moonraker service
```
sudo systemctl stop moonraker
```

3. Restore the Moonraker database
Upload the backed-up `moonraker-db-2026-01-20_14-32-10.tar.gz` (example name) back to:
```
/home/mks/
```

Start the restore script on your database:
```
~/moonraker/scripts/restore-database.sh ~/moonraker-db-2026-01-20_14-32-10.tar.gz
```


4.Restart the Moonraker service
```
sudo service moonraker start
```

## Next Chapter:
[Installation Tour #1: You have a stock system or want to start fresh (recommended)](https://github.com/Phil1988/FreeDi/wiki/Tour-%231:-Requirements)<br>
OR<br>
[Installation Tour #2: You have already installed a custom OS and only want to add FreeDi to get the Display funtionality](https://github.com/Phil1988/FreeDi/wiki/Tour-%232:-Requirements)