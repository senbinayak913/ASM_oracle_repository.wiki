## To identify the number of diskgroup ,status from below query.

``select group_number, name, state, type from v$asm_diskgroup;``

<img width="598" height="117" alt="image" src="https://github.com/user-attachments/assets/856ea558-ebfc-43b7-b4be-26a3bf9c3ac7" />

## Size of ASM Diskgroup
``select name ,state,type,round(total_mb/1024,2) as "sizeGB", round(free_mb/1024,2) as "Available_GB", case when total_mb = 0 then 0 else round((total_mb - free_mb)/total_mb *100,2) end as "USED%" from v$asm_diskgroup;``

<img width="1906" height="156" alt="image" src="https://github.com/user-attachments/assets/c7205c0a-0529-4c05-8445-6f5787f2a516" />

## Check Datafile, Controlfile, Logfile existence in respective Diskgroup.
``select distinct regexp_substr(name,'+.*\/') from v$datafile;``
``select distinct regexp_substr(member,'+.*\/') from v$logfile;``
``select distinct regexp_substr(name,'+.*\/') from v$tempfile;``

<img width="750" height="312" alt="image" src="https://github.com/user-attachments/assets/f7702453-0e52-4e55-a94f-1244d31a07b5" />

## Check the compatibility version for below diskgroup.
``SELECT name AS diskgroup, substr(compatibility,1,12) AS asm_compat,substr(database_compatibility,1,12) AS db_compat FROM V$ASM_DISKGROUP; ``

<img width="1351" height="208" alt="image" src="https://github.com/user-attachments/assets/960e42fe-7b45-43a3-8c9d-9fa6d942e6be" />

## Validate Unused Disk
``SQL> select a.inst_id, a.name, b.path, b.MOUNT_DATE,b.header_status,b.TOTAL_MB/1024 as Total_GB from gv$asm_disk b, gv$asm_diskgroup a where a.group_number(+)=b.group_number and a.inst_id(+)=b.inst_id order by path, inst_id;``

<img width="1212" height="161" alt="image" src="https://github.com/user-attachments/assets/0cb1200b-c766-48e8-bf00-13be1e9f49d3" />

## ASMCMD Commands

cd	Changes the current directory to the specified directory
du	Displays the total disk space occupied by ASM files
find	Lists the paths of all name under the specified directory
ls +DATA/P9494	Lists the contents of an ASM directory
lsct	Lists information about current ASM clients
lsdg	Lists all disk groups and their attributes
mkalias	Creates an alias for a system generated filename
mkdir	Creates ASM directories
pwd	Displays the path of the current ASM directory
rm or rm -f	Deletes the specified ASM files or directories
rmalias	Deletes the specified alias
lsdsk	Lists disks visible to ASM
md_backup	Creates a backup of all of the mounted disk groups
md_restore	Restores disk groups from a backup
mkalias	Creates an alias for system generated filenames
remap	Repairs a range of physical blocks on a disk
cp	Copies files into and out of ASM
ASMLIB Commands

/etc/init.d/oracleasm start
/etc/init.d/oracleasm stop
/etc/init.d/oracleasm restart
/etc/init.d/oracleasm configure
/etc/init.d/oracleasm status
/etc/init.d/oracleasm enable
/etc/init.d/oracleasm disable
/etc/init.d/oracleasm listdisks
/etc/init.d/oracleasm deletedisk
/etc/init.d/oracleasm scandisks
/etc/init.d/oracleasm querydisk
/dev/sdd1
/etc/init.d/oracleasm createdisk VOL1 /dev/sdb1
/etc/init.d/oracleasm renamedisk
/dev/sdb1 VOL1
ASM Dictionary Views

v$asm_alias
Lists all aliases in all currently mounted diskgroups

v$asm_client
Lists all the databases currently accessing the diskgroups

v$asm_disk
Lists all the disks discovered by the ASM instance

v$asm_diskgroup
Lists all the diskgroups discovered by the ASM instance

v$asm_file
Lists all files that belong to diskgroups mounted by the ASM instance.

v$asm_operation
Reports information & Rebalance activity about current active operations.

v$asm_template
Lists all the templates currently mounted by the ASM instance.

v$asm_diskgroup_stat
Same as v$asm_diskgroup but does discover new diskgroups.

v$asm_disk_stat
Same as v$asm_disk but does not discover new disks.

