## Init placeholder ##
### This page is here as a placeholder until I can get it better organized. ###

ssh debian@buffalo

password
```
$ su root
```
password
```
# apt-get update
# apt-get install vim man locate
# apt-get install samba
```
Whenever i did a command it would never be found. Adding these lines fixed that.
I added the sbin paths to the user debian as well but it's not recommended.
```
# echo "export PATH=\"/bin:/usr/bin:/usr/local/bin:\$HOME/bin:\$PATH\"" >> /home/debian/.profile
# echo "export PATH=\"/bin:/usr/bin:/usr/local/bin:/sbin:/usr/sbin:/usr/local/sbin:\$HOME/bin:\$PATH\"" >> /root/.profile
# exit
$ su root
```
password
```
# gdisk /dev/sda
Command (? for help): r
	
Recovery/transformation command (? for help): h
	
WARNING! Hybrid MBRs are flaky and dangerous! If you decide not to use one,
just hit the Enter key at the below prompt and your MBR partition table will
be untouched.
	
Type from one to three GPT partition numbers, separated by spaces, to be
added to the hybrid MBR, in sequence: 1 2 3
Place EFI GPT (0xEE) partition first in MBR (good for GRUB)? (Y/N): N
	
Creating entry for GPT partition #1 (MBR partition #1)
Enter an MBR hex code (default 83): 
Set the bootable flag? (Y/N): N

Creating entry for GPT partition #2 (MBR partition #2)
Enter an MBR hex code (default 83): 
Set the bootable flag? (Y/N): N
	
Creating entry for GPT partition #3 (MBR partition #3)
Enter an MBR hex code (default 83): 
Set the bootable flag? (Y/N): N
	
Recovery/transformation command (? for help): w
	
Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!
	
Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sda.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
```
I have to revisit these commands
```
# gdisk /dev/sda
Command (? for help): n
4
<enter>
<enter>
```	
Shutdown the NAS
```	
# shutdown -h +1
```
After the os has shutdown turn the power switch to off.

My buffalo ls-wtgl-v3 has an issue and you must issue the shutdown command AND 
turn it off, wait awhile, then turn it back on.

My buffalo ls-wtgl-v3 had a furter issue even after turning it back on it would
not boot correctly and I would have to unplug it then plug it back in.

ssh debian@buffalo

password
```
$ su root
```
password
```
# mdadm --create --verbose /dev/md93 --level=0 --raid-devices=2 /dev/sda4 /dev/sdb4
# cat /proc/mdstat
# mkfs -t ext4 -F /dev/md93
# mkdir -p /mnt/raid-array/md93
# mount /dev/md93 /mnt/raid-array/md93/
# df -h -x devtmpfs -x tmpfs
# ls -l /mnt/raid-array/md93/
# mkdir /mnt/raid-array/md93/basedir
# chmod 777 /mnt/raid-array/md93/basedir
# vim /etc/samba/smb.conf
```
Add these lines to your smb.conf file
```
[public]
comment = Buffalo LS-WTGL Public
path = /mnt/raid-array/md93/basedir/
browseable = yes
writeable = yes
;read only = yes
create mask = 0777
directory mask = 0777
;valid users = %S
guest ok = yes
```
Write and Quit vim by using `:wq`

Restart Samba
```
# /etc/init.d/smbd restart
# /etc/init.d/nmbd restart
```	
