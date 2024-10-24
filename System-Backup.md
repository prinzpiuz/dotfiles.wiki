System Backup Policy

https://forum.restic.net/t/lack-of-documentation-on-how-to-do-a-full-system-back-up/659
https://www.youtube.com/watch?v=FIAxzzE45Sg&t=0s
https://wiki.archlinux.org/title/Genfstab
https://wiki.gentoo.org/wiki/Chroot
https://help.ubuntu.com/community/BackupYourSystem/TAR
https://forum.restic.net/t/advice-on-full-system-backup-and-restore/5613/10


https://help.ubuntu.com/community/BackupYourSystem/TAR#Restoring

https://github.com/garethgeorge/backrest

https://github.com/creativeprojects/resticprofile/#resticprofile

restic -r sftp:user@host:/srv/restic-repo init

```sudo -u restic /home/restic/bin/restic backup --repo sftp:prinzpiuz@192.168.29.196:/media/prinzpiuz/backups/Workstation --one-file-system --exclude-file=exclude_files_list.txt --tag workstation --dry-run --verbose /```


restoring was not tested properly, but in a case of emergency my plan will be like 
- install a Netinstall of same os and version
- install restic in it 
- test weather restic is working properly by listing snapshots
- restore the latest backup to target in my case it will be / 
- chroot and re-configure grub
- reboot
- refernces
	- https://forum.restic.net/t/bare-metal-restore-from-restic-repo-worked-fine/1651
	- https://forum.restic.net/t/lack-of-documentation-on-how-to-do-a-full-system-back-up/659/7
