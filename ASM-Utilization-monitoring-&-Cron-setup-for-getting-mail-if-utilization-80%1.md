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
