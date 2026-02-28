
# Assignment 1
### Create pfile from spfile to location '/home/oracle/init<sid.ora>'
<img width="696" height="85" alt="image" src="https://github.com/user-attachments/assets/458e5afa-7c2f-4e3f-b72a-ea658c089ee8" />
<img width="785" height="537" alt="image" src="https://github.com/user-attachments/assets/074c388d-4bd6-470a-9b6a-1078187d1e4a" />

### Create password file with sys password as oracle1
<img width="492" height="65" alt="image" src="https://github.com/user-attachments/assets/e17a50e9-426b-4f02-a039-da30081a1fb0" />
<img width="677" height="200" alt="image" src="https://github.com/user-attachments/assets/2e45ead9-8637-4937-a00c-e67f6777832c" />

### Create parameterfile in different location /u01 & start the DB to up and running condition
<img width="912" height="340" alt="image" src="https://github.com/user-attachments/assets/0e0324df-a824-40cc-9ee3-a695145106a4" />

### How to check all parameters associated with database?
<img width="807" height="741" alt="image" src="https://github.com/user-attachments/assets/2040a916-fac3-4b60-8b4c-c570ff15b9f5" />

### How to change specific parameters with Scope=both/spfile/memory?
`alter system set open_cursors=500 scope=both;`
<img width="761" height="436" alt="image" src="https://github.com/user-attachments/assets/0a3756c1-5729-4fe6-a934-91591214973f" />

`SQL> alter system set open_cursors=500 scope=memory;`
<img width="847" height="547" alt="image" src="https://github.com/user-attachments/assets/bce0edea-08c9-4873-aaa5-ad020beaf279" />

`alter system set processes=400 scope=spfile;`
<img width="732" height="722" alt="image" src="https://github.com/user-attachments/assets/e6d4e454-71c3-4ca0-8cb7-4ccb3f1cfc77" />

### How to check which parameter files required DB bounce for the changes to get reflected?
Those are DEFERRED
<img width="700" height="278" alt="image" src="https://github.com/user-attachments/assets/25a48944-6067-4daa-b59a-5f0b5c8e1a6e" />

### How to check which parameter files which can be change dynamically ?
`select NAME, VALUE,ISSYS_MODIFIABLE from v$parameter where ISSYS_MODIFIABLE = 'IMMEDIATE';`
<img width="1208" height="687" alt="image" src="https://github.com/user-attachments/assets/841bc49c-28bf-46c4-bd58-69df5020bc73" />

### How to check which parameter files cannot be changed?
`select NAME, VALUE,ISSYS_MODIFIABLE from v$parameter where ISSYS_MODIFIABLE ='FALSE';`
<img width="1236" height="541" alt="image" src="https://github.com/user-attachments/assets/30fcce05-8102-41e6-af4f-a0b97154a052" />


# Assignment 2 PROCESS & SESSION:

### How to check total/active/inactive session?
`select count(*) as total_session from v$session;`
<img width="487" height="92" alt="image" src="https://github.com/user-attachments/assets/c5e03a11-dd11-4108-9a05-88055e63604e" />

`select status,count(*) from v$session group by status;`
<img width="538" height="117" alt="image" src="https://github.com/user-attachments/assets/98a02145-79c3-47dd-beea-ef242e4d8464" />

### How to identify and kill inactive session?
`select username,status,count(*) from v$session where username is not null group by username,status order by username;`
<img width="740" height="82" alt="image" src="https://github.com/user-attachments/assets/15f614e6-95a2-487d-9e65-f701b660349c" />

### How to kill multiple inactive session via script?
<img width="472" height="68" alt="image" src="https://github.com/user-attachments/assets/a5963507-a247-4c96-83a4-d3a544aa0264" />


### Commands to check blocking session?
`select blocking_session,sid,serial#,wait_class,seconds_in_wait from v$session where blocking_session is not null;`
<img width="1061" height="70" alt="image" src="https://github.com/user-attachments/assets/4b313065-09ee-4c0e-b723-6f299fa9b25f" />

### How to increase process parameters?
`ALTER SYSTEM SET processes = 500 SCOPE=SPFILE;`
<img width="688" height="352" alt="image" src="https://github.com/user-attachments/assets/e04e5daa-961b-47e3-966f-36e415bb03de" />

# Assignment 3: ARCHIVELOG:


### How to set recovery file destination to '/u01/app/oracle/FRA'
`alter system set db_recovery_file_dest_size = 8900 scope=both;`
<img width="731" height="73" alt="image" src="https://github.com/user-attachments/assets/74deb41d-b571-4818-923e-e5d541823ce1" />

### How to set recovery file destination Size to 8900MB.
`SQL> alter system set db_recovery_file_dest_size = 8900 scope=both;`
<img width="612" height="68" alt="image" src="https://github.com/user-attachments/assets/be0f41b8-a040-4c25-8ead-115addf8ddad" />

Before
<img width="732" height="132" alt="image" src="https://github.com/user-attachments/assets/3b88d67a-02cc-43de-824a-50ffa890a37e" />
After
<img width="730" height="186" alt="image" src="https://github.com/user-attachments/assets/f0c46233-a69f-4a02-a380-bf21e7e80c2f" />

### How to enable archivelog?
`alter database open;`

<img width="523" height="507" alt="image" src="https://github.com/user-attachments/assets/710ae761-a392-430e-a50d-c5ae1fd68e35" />

### How to disable archivelog?

`alter database noarchivelog;`
<img width="532" height="505" alt="image" src="https://github.com/user-attachments/assets/903160eb-00c5-4c69-bc00-23bde95b579d" />


### How to Check size of archive generation per day ?
`SQL>  SELECT TO_CHAR(first_time, 'YYYY-MM-DD') AS archive_date,SUM(blocks * block_size) as MB FROM v$archived_log GROUP BY TO_CHAR(first_time, 'YYYY-MM-DD') ORDER BY archive_date;`
<img width="1661" height="182" alt="image" src="https://github.com/user-attachments/assets/0d07c206-ccf0-4edd-8ba4-1a935ddcaefe" />

### How to check FRA Usage?
`select SPACE_LIMIT/1024/1024/1024 as fra_size,SPACE_USED/1024/1024/1024 as used_gb,SPACE_RECLAIMABLE/1024/1024/1024 as reclaimable_gb from v$recovery_file_dest;`

<img width="1527" height="111" alt="image" src="https://github.com/user-attachments/assets/71bdb689-0bef-4059-8897-c7fd51c46a5c" />

# Assignment 3: DB CREATE/DROP & MULTIPLEXING:
## Manual Database Creation









