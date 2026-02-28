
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

step 1 : Go to the dbs location and you will find there init.ora copy that txt to create initorcl file
<img width="768" height="295" alt="image" src="https://github.com/user-attachments/assets/64967d58-4134-454a-be23-32978401aefa" />

step 2 : Read init.ora file
`cat init.ora`
<img width="708" height="330" alt="image" src="https://github.com/user-attachments/assets/a729d489-c138-4fa0-b75e-98e6469dfbea" />

step 3: Copy that txt to create initorcl file
<img width="383" height="21" alt="image" src="https://github.com/user-attachments/assets/d25a392c-2ea4-40dd-b6cc-e5a41ad9e394" />

Make the changes using vi editor like db_name ,adump file location, controlfile location
<img width="993" height="288" alt="image" src="https://github.com/user-attachments/assets/543c7034-f2cc-4ae7-acd4-d6a296c27aa7" />

step 4: check the changes
<img width="998" height="315" alt="image" src="https://github.com/user-attachments/assets/11b720c6-bce3-4ee6-955b-f5503933b8bb" />

step 5: create directories for adump and controlfile location
<img width="933" height="40" alt="image" src="https://github.com/user-attachments/assets/760d4d3a-c466-411a-b58e-25861674bc47" />

step 6: crete password file 
i. add the location to /etc/oratab
<img width="380" height="18" alt="image" src="https://github.com/user-attachments/assets/652c3225-40c8-434a-9cc7-30a5d5826ea7" />
<img width="491" height="66" alt="image" src="https://github.com/user-attachments/assets/68dc13aa-3d08-4b2d-ba79-7108fe7883b5" />

ii. set environment variable
<img width="496" height="52" alt="image" src="https://github.com/user-attachments/assets/4144c78e-d297-40fc-9a15-2028640182ad" />

iii. create directory
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost dbs]$ mkdir -p /u01/app/oracle/oradata/orcl
[oracle@localhost dbs]$ chown -R oracle:oinstall /u01/app/oracle/oradata
[oracle@localhost dbs]$ chmod -R 775 /u01/app/oracle/oradata
<img width="672" height="51" alt="image" src="https://github.com/user-attachments/assets/1d832b56-3844-4907-b4ca-2c23a0ac7ebb" />

iv. Create password file and set password as ora@2026
<img width="802" height="437" alt="image" src="https://github.com/user-attachments/assets/8af7a4b8-e7a0-49d7-b15d-621e7d0c8a3b" />

v. startup nomount

step 7: run this sprit to create db
<img width="458" height="22" alt="image" src="https://github.com/user-attachments/assets/cced925e-aa33-4d21-8125-b6b117ad7dca" />
<img width="748" height="462" alt="image" src="https://github.com/user-attachments/assets/19ee158b-c04e-435f-a1e3-d9cf9322c2e4" />


1.run this sprit
<img width="627" height="71" alt="image" src="https://github.com/user-attachments/assets/4d9aebba-291a-4814-9739-c3177981bd43" />

2. run this
<img width="307" height="38" alt="image" src="https://github.com/user-attachments/assets/261ab143-2629-48f9-9479-3f29cfff3316" />

3. run
<img width="306" height="23" alt="image" src="https://github.com/user-attachments/assets/6781d548-da11-45a3-88d9-713a73d64288" />

4.
<img width="311" height="41" alt="image" src="https://github.com/user-attachments/assets/3191ea74-905c-40f3-9e98-ec7b9331a41f" />

### Drop database manually

step 1. set environment then startup mount
<img width="673" height="527" alt="image" src="https://github.com/user-attachments/assets/fa7baa4d-ff9d-49e4-b5b7-b2791493043c" />

step 2: Place database in restricted mode and then drop database

<img width="811" height="245" alt="image" src="https://github.com/user-attachments/assets/1d012908-27eb-4c04-b420-105efa50e6f5" />

step 3: check all file deleted or not
<img width="830" height="613" alt="image" src="https://github.com/user-attachments/assets/fdb0e41a-5465-45d3-aef1-0a666673be1e" />


## Multiplexing of Controlfile to location '/u02/app/control03.ctl'

step 1 make a new directory called u02
<img width="478" height="55" alt="image" src="https://github.com/user-attachments/assets/02b15b4c-6aa7-4e04-a7a6-0246104b8cd1" />

step 2: controlfile location and copy to u02
<img width="743" height="147" alt="image" src="https://github.com/user-attachments/assets/087550ce-2f3a-407f-8b4a-fecd61679771" />
<img width="827" height="23" alt="image" src="https://github.com/user-attachments/assets/a7d47660-fa57-4a26-8aa7-0ce903cd35ac" />

step 3 : multiplexing
<img width="1583" height="75" alt="image" src="https://github.com/user-attachments/assets/4450ad4b-6f18-4d28-acd3-02ec710b1d3e" />

step 4:
<img width="847" height="430" alt="image" src="https://github.com/user-attachments/assets/165b0ea7-1db8-4558-913e-7bfa7c19fec4" />

Multiplexing of Group & Member of Redologfile to different location.

<img width="757" height="276" alt="image" src="https://github.com/user-attachments/assets/e365a867-fc17-4bd1-bda2-6f1cd2c91d63" />
<img width="866" height="216" alt="image" src="https://github.com/user-attachments/assets/1337c946-d78e-4a8b-9009-6cbb4bbd8743" />
<img width="696" height="225" alt="image" src="https://github.com/user-attachments/assets/a3ce552a-43b4-47ef-8a08-5e8114d5f36b" />

How to resize relogfile (say from 50MB to 100MB)

# Assignment 5: Startup & Shutdown Stages

How to start DB in restricted mode.
How to bring DB to no restricted mode.
<img width="680" height="571" alt="image" src="https://github.com/user-attachments/assets/c88708c1-76fd-4126-96a5-2ccc1b8ca11c" />





















