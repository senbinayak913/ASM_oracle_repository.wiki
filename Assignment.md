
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

# Assignment 4: DB CREATE/DROP & MULTIPLEXING:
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

# Assignment 6: Listener & TNSnames

Create listener with port 1721 via netmgr
<img width="750" height="623" alt="image" src="https://github.com/user-attachments/assets/20745fe3-dbaa-477a-a81a-758bb8a51088" />

Create TNSnames file with manual method
`cd /u01/app/oracle/product/19.0.0/dbhome_1/network/admin`
`vi tnsnames.ora`

<img width="990" height="660" alt="image" src="https://github.com/user-attachments/assets/f2a44618-8df2-4917-b2ff-cc2db548af44" />
<img width="1425" height="582" alt="image" src="https://github.com/user-attachments/assets/0dfedf65-504f-417c-8d9c-87d31a954a44" />

3.Perform DB connectivity using service name:
-> When Listener is down.
-> When Listener is up.
`conn scott/tiger@PROD`

<img width="366" height="71" alt="image" src="https://github.com/user-attachments/assets/a9a02012-b762-4082-b388-77e6a67d5bd6" />

`lsnrctl start listener1`
<img width="840" height="567" alt="image" src="https://github.com/user-attachments/assets/e1b7ca0c-f136-4f9b-a8da-7455773ac3c4" />

`lsnrctl stop listener1`
<img width="760" height="151" alt="image" src="https://github.com/user-attachments/assets/69af2448-c166-4a52-a3f5-120e5fd7a8e3" />

How to stop, start the Listener Process?
<img width="913" height="706" alt="image" src="https://github.com/user-attachments/assets/3a3bdf83-08b8-4c4c-ae19-642b81ce0c20" />

How to check status of listener?
`lsnrctl status listener1`
<img width="850" height="437" alt="image" src="https://github.com/user-attachments/assets/f5215705-1f33-4b3a-a05f-d14f47532f03" />

What command you will use to reload listener?
`lsnrctl reload listener1`
<img width="778" height="145" alt="image" src="https://github.com/user-attachments/assets/7e4033bd-89e2-43d8-82bc-d379b06df2ec" />

How to check listener status from OS prompt.?
`[oracle@localhost ~]$ ps -ef | grep tnslsnr`
oracle    5324     1  0 21:36 ?        00:00:00 /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr listener1 -inherit
oracle    5469  3362  0 21:38 pts/0    00:00:00 grep --color=auto tnslsnr

How to kill listener process (PID) from OS prompt?
`[oracle@localhost ~]$ kill -9 5324`
<img width="1072" height="273" alt="image" src="https://github.com/user-attachments/assets/762aaab4-c00f-4093-a0eb-0c273bc015bf" />

How to check listener logs?
`cd /u01/app/oracle/diag/tnslsnr/localhost/listener1/trace`
<img width="1101" height="672" alt="image" src="https://github.com/user-attachments/assets/3504e19c-db2c-40dd-a9c4-5af4c6c90bb2" />

# Assignment 7: Tablespace and datafiles

Create a tablespace sha_tb01
`SQL> create tablespace sha_tb01 datafile '/u01/app/oracle/oradata/PROD/shadb01.dbf' size 50m autoextend on;`
<img width="973" height="65" alt="image" src="https://github.com/user-attachments/assets/51bc9f58-2dbe-40d0-bbd0-3b6ed1610168" />

Create a datafile named sha_tb01.dbf in /opt/stage/shadb01.dbf with size 2g.
`alter tablespace sha_tb01 add datafile '/u01/app/oracle/oradata/PROD/shadb02.dbf' size 2g autoextend on;`
<img width="1030" height="57" alt="image" src="https://github.com/user-attachments/assets/16f37035-84b8-40a7-97f2-9bd8b8e9af4d" />

How to resize datafile sha_tb01.dbf to 4GB
`alter database datafile'/u01/app/oracle/oradata/PROD/shadb01.dbf' resize 4g;`
<img width="732" height="60" alt="image" src="https://github.com/user-attachments/assets/92808e4f-23a7-42c3-8ffe-eb9f7530e60e" />

How to check the list of datafiles and tablespaces in the database.
`SELECT file_id, file_name, tablespace_name, bytes/1024/1024 AS size_mb FROM dba_data_files;`
<img width="831" height="772" alt="image" src="https://github.com/user-attachments/assets/b61c79eb-ad8c-4067-820c-91b091c49059" />

`select  FILE_ID,FILE_NAME,TABLESPACE_NAME,BYTES from dba_data_files;`
<img width="692" height="521" alt="image" src="https://github.com/user-attachments/assets/2b75b14a-7175-44ec-92e1-06511fac20ea" />

`SELECT tablespace_name, status, contents FROM dba_tablespaces;`
<img width="625" height="237" alt="image" src="https://github.com/user-attachments/assets/2002100b-ad12-4574-a371-0bcc67eb8add" />

How will you check the number of datafiles and its size which belongs to spcific tablespace.
<img width="815" height="187" alt="image" src="https://github.com/user-
attachments/assets/01d698c3-5e2c-4712-90c1-b33924459ca9" />

# TEMP TABLESPACE:
Create temp datafile sha_tmp with 200M size

`create temporary tablespace sha_temp tempfile'/u01/app/oracle/oradata/PROD/shatemp01.dbf' size 200m autoextend on;`
<img width="1087" height="57" alt="image" src="https://github.com/user-attachments/assets/56e1673b-137b-4082-8733-a2ab2e940c8d" />

check number of temp datafile with size
`select FILE_NAME,BYTES from dba_temp_files;`
<img width="672" height="161" alt="image" src="https://github.com/user-attachments/assets/9e8c40a4-486c-4302-8dfb-adc42c87649c" />

# Undo Tablespace
How to add undo datafile with size 1g
`alter tablespace UNDOTBS1 add datafile'/u01/app/oracle/oradata/PROD/undotbs02.dbf' size 1g autoextend on;`
<img width="1005" height="295" alt="image" src="https://github.com/user-attachments/assets/d615adde-be5f-4422-a1ec-cd9faa82b962" />

How to check undo retension parameter at Database level?
`SHOW PARAMETER undo_retention;`
<img width="736" height="91" alt="image" src="https://github.com/user-attachments/assets/ed038fc7-d428-4b73-b2c0-41a0122a130f" />

How to increase undo retention policy for 1Day?
`alter system set undo_retention = 86400 scope=both;`
<img width="720" height="161" alt="image" src="https://github.com/user-attachments/assets/cd7cb637-9334-4398-ab83-b2e40b7d32dd" />

How to drop undo datafile?
`alter tablespace UNDOTBS1 drop datafile'/u01/app/oracle/oradata/PROD/undotbs02.dbf';`
<img width="828" height="67" alt="image" src="https://github.com/user-attachments/assets/f9d3b3b5-3c1c-4e05-92a6-37f77ca71e8f" />


# Assignment 8: user management

Create a user named as SHAUSR
<img width="388" height="62" alt="image" src="https://github.com/user-attachments/assets/ce513d25-994d-4b11-af0f-f228dbf7e29b" />

How to check number of user and their account status at DB level?
<img width="782" height="102" alt="image" src="https://github.com/user-attachments/assets/7636f248-13c5-4175-ac0b-be1b7f4ec54b" />

How to lock user account?
<img width="840" height="175" alt="image" src="https://github.com/user-attachments/assets/32ab00c8-b3d9-4c72-9a6a-1776971a9bfd" />

How to unlock User account?
<img width="790" height="157" alt="image" src="https://github.com/user-attachments/assets/e05d9bab-1fbf-47ac-97e7-d496ce8946bc" />

How to identify the default tablespace allocated to particular user?
<img width="862" height="120" alt="image" src="https://github.com/user-attachments/assets/defae60a-2908-44bf-8917-da8076e8b6b5" />

How to drop a user normally and with cascade option?
<img width="733" height="132" alt="image" src="https://github.com/user-attachments/assets/2c80d514-14b2-4884-887d-592beb036b10" />
<img width="457" height="137" alt="image" src="https://github.com/user-attachments/assets/f2c10a7d-c558-467d-ac54-5f3aeb5d8780" />

How to check system privilege assinged to a user?
<img width="571" height="297" alt="image" src="https://github.com/user-attachments/assets/ccd47047-5ece-4425-ae78-a79ea1add145" />

# PRIVILEGES MANAGEMENT

Grant system privileges (create session, create tablespace) to SHAUSR
<img width="847" height="167" alt="image" src="https://github.com/user-attachments/assets/a07fbc5b-7a66-4e9a-b17f-1d21b33f8fbc" />

Grant same system privileges to SHAUSRI WITH ADMIN OPTION
<img width="755" height="123" alt="image" src="https://github.com/user-attachments/assets/9a2446a4-b049-41da-8c82-b4ed173ef731" />

How to check which user has ADMIN privileges?
<img width="947" height="127" alt="image" src="https://github.com/user-attachments/assets/c05bb845-936f-4b6f-9fed-820eec20a5de" />

Grant object privileges (SELECT, INSERT) on HR.EMPLOYEES to SHAUSR
<img width="733" height="170" alt="image" src="https://github.com/user-attachments/assets/64cb9d6d-3bf9-4727-b7d7-ea08d46ef78c" />
insert into hr.employees( EMPLOYEE_ID, FIRST_NAME,LAST_NAME,EMAIL, HIRE_DATE,JOB_ID) values (207,'Binayak','Sen','binayak@gamil.com',sysdate,'IT_PROG');
<img width="805" height="202" alt="image" src="https://github.com/user-attachments/assets/f6c074a4-d319-42d1-8743-254e3ea92902" />

Grant object privileges (SELECT, UPDATE) to SHAUSRI with GRANT OPTION
<img width="512" height="66" alt="image" src="https://github.com/user-attachments/assets/e61144f0-408f-408f-8961-c961e92b8462" />

# Assignment : Role and profile

Create a role named SHARI
`SQL> create role SHAR1;`

Grant CREATE SESSION & CREATE TABLESPACE privileges to role
`SQL> grant create session , create tablespace to SHAR1;`
<img width="576" height="140" alt="image" src="https://github.com/user-attachments/assets/3d8973b2-e032-4492-b95e-a7067bbaad02" />

Grant role SHARI to user SHAUSR
`grant SHAR1 to SHAUSR;`
<img width="507" height="250" alt="image" src="https://github.com/user-attachments/assets/8246f249-0f82-4dae-a32a-c3a861043518" />

Revoke role SHARI from user SHAUSR
`REVOKE SHAR1 FROM SHAUSR;`
<img width="332" height="58" alt="image" src="https://github.com/user-attachments/assets/4b42a72d-6a3e-462b-b2d7-f0bd3586a6db" />


How to check what privileges a role has?
`select * from dba_tab_privs where grantee='SHAR1';`
`select * from dba_sys_privs where grantee='SHAR1';`
`select * from DBA_ROLE_PRIVS where GRANTEE ='SHAR1';`

<img width="723" height="716" alt="image" src="https://github.com/user-attachments/assets/ce4c3344-d592-4bdb-804c-0edad70af6e4" />

6. How to check how many roles are created at DB level?
`select count(*) from dba_roles;`
<img width="377" height="102" alt="image" src="https://github.com/user-attachments/assets/2dc46947-47fc-419f-b1c1-70e7e1b8845a" />

## PROFILE 
1. How to check which profile is the default?
`select  PROFILE, RESOURCE_NAME,RESOURCE_TYPE,LIMIT from dba_profiles where PROFILE ='DEFAULT'`
<img width="1117" height="465" alt="image" src="https://github.com/user-attachments/assets/d6dd220b-88e5-49ca-a5d1-856012e79c2b" />

2. Create a profile with password limits: PASSWORD GRACE TIME 10
3. Create a profile with resource limits: SESSIONS PER USER UNLIMITED

`create PROFILE SHA_PR limit SESSIONS_PER_USER UNLIMITED PASSWORD_GRACE_TIME 10;`
<img width="801" height="70" alt="image" src="https://github.com/user-attachments/assets/c73eb86e-9989-4305-be95-8f791c0078d1" />

4.How to assinged profile SHA PR to user SHAUSR
`alter user SHAUSR PROFILE SHA_PR;`
<img width="362" height="67" alt="image" src="https://github.com/user-attachments/assets/4ce1711b-06d3-4892-90c2-acd9057acd1c" />

