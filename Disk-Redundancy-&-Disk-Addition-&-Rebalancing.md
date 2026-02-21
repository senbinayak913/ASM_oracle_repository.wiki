## Go to setting -> storage ->click to add disk -> create a new disk

<img width="956" height="587" alt="image" src="https://github.com/user-attachments/assets/6968a098-da16-4b30-8397-aa93689a3b7b" />

## step 1 check the new disk
[root@localhost ~]# lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb           8:16   0   30G  0 disk 
├─sdb2        8:18   0   20G  0 part 
└─sdb1        8:17   0   10G  0 part 
sr0          11:0    1 50.7M  0 rom  /run/media/root/VBox_GAs_7.2.2
sdc           8:32   0   20G  0 disk 
sda           8:0    0   50G  0 disk 
├─sda2        8:2    0   49G  0 part 
│ ├─ol-swap 252:1    0  3.9G  0 lvm  [SWAP]
│ └─ol-root 252:0    0 45.1G  0 lvm  /
└─sda1        8:1    0    1G  0 part /boot
[root@localhost ~]# oracleasm listdisks
DATA1
FRA1

#step 2 create a new disk
[root@localhost ~]# oracleasm createdisk DATA2 /dev/sdc
Device "/dev/sdc" is not a partition
[root@localhost ~]# fdisk /dev/sdc
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0x7763b7f4.

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): 
Using default response p
Partition number (1-4, default 1): 
First sector (2048-41943039, default 2048): 
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-41943039, default 41943039): 
Using default value 41943039
Partition 1 of type Linux and of size 20 GiB is set

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
[root@localhost ~]# lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sdb           8:16   0   30G  0 disk 
├─sdb2        8:18   0   20G  0 part 
└─sdb1        8:17   0   10G  0 part 
sr0          11:0    1 50.7M  0 rom  /run/media/root/VBox_GAs_7.2.2
sdc           8:32   0   20G  0 disk 
└─sdc1        8:33   0   20G  0 part 
sda           8:0    0   50G  0 disk 
├─sda2        8:2    0   49G  0 part 
│ ├─ol-swap 252:1    0  3.9G  0 lvm  [SWAP]
│ └─ol-root 252:0    0 45.1G  0 lvm  /
└─sda1        8:1    0    1G  0 part /boot
[root@localhost ~]# oracleasm createdisk DATA2 /dev/sdc1
Writing disk header: done
Instantiating disk: done
[root@localhost ~]# oracleasm listdisks
DATA1
DATA2
FRA1


## step 3 Add Disk to +DATA from grid user
SQL> SELECT path, name FROM v$asm_disk;

PATH
--------------------------------------------------------------------------------
NAME
------------------------------
/dev/oracleasm/disks/DATA2


/dev/oracleasm/disks/FRA1
FRA_0000

/dev/oracleasm/disks/DATA1
DATA_0000


## step 4 add DATA to diskgroup
SQL> ALTER DISKGROUP DATA ADD DISK '/dev/oracleasm/disks/DATA2';

Diskgroup altered.

SQL> SELECT name, total_mb, free_mb FROM v$asm_diskgroup;

NAME				 TOTAL_MB    FREE_MB
------------------------------ ---------- ----------
DATA				    30716      23684
FRA				    20476      20288
