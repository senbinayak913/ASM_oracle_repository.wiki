# what is FRA
FRA is a storage area in Oracle Database that automatically stores and manages backup and recovery files.

## Purpose of FRA
It can contain:

* Archived redo logs
* RMAN backups
* Control file autobackups
* Flashback

## Location of FRA
<img width="777" height="293" alt="image" src="https://github.com/user-attachments/assets/a1389375-2856-4357-96d2-2789de795331" />



## How the Fast Recovery Area (FRA) usages
``select file_type,percent_space_used,percent_space_reclaimable,number_of_files from v$recovery_area_usage;``

<img width="990" height="235" alt="image" src="https://github.com/user-attachments/assets/b91f9e6d-86ee-4bf5-af42-0c822e7d2a41" />

## how much space is used and total allocated space
``select space_used /1024/1024/1024 "space_used(gb)",space_limit /1024/1024/1024 "space_limit(gb)" from v$recovery_file_dest;``

<img width="1167" height="95" alt="image" src="https://github.com/user-attachments/assets/2ab7caa4-3148-40e2-838a-eb20119e48af" />

``SQL> select name, ceil(space_limit /1024/1024),ceil(space_used /1024/1024),decode( nvl( space_used, 0),0,0,``
 ``2 ceil ( ( space_used / space_limit) * 100) ) pct_used from v$recovery_file_dest;``

<img width="1015" height="118" alt="image" src="https://github.com/user-attachments/assets/6985e5c8-fcbf-4717-8761-c8172ef00319" />

# Archive log
An archive log is a saved copy of redo log files that allows the database to recover committed transactions in case of failure.
``select THREAD#, SEQUENCE#,FIRST_TIME,COMPLETION_TIME,BLOCKS, BLOCK_SIZE,BLOCKS * BLOCK_SIZE / 1024 / 1024 as size_mb from v$archived_log order by COMPLETION_TIME desc;``

<img width="1588" height="308" alt="image" src="https://github.com/user-attachments/assets/a8200f76-fe81-4a29-85b7-f718c3d59979" />

## Total archive log size generated per day
``select to_char(COMPLETION_TIME,'YYYY-MM-DD') as archivelog_date, sum(BLOCKS * BLOCK_SIZE) /1024/1024 as size_mb from v$archived_log group by to_char(COMPLETION_TIME,'YYYY-MM-DD') order by archivelog_date desc;``

<img width="1898" height="196" alt="image" src="https://github.com/user-attachments/assets/a19d5076-c53a-49f6-b900-31fe49ca6c36" />


