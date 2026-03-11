## First we creating a user called Jim

``SQL> create user Jim identified by gordon account unlock;``
``SQL> grant create session , create table to Jim;``

<img width="556" height="128" alt="image" src="https://github.com/user-attachments/assets/35d16e65-ae02-46cf-a98b-c852d71fa0c5" />
**createing employees table on Jim schema**

``create table employees (empId int primary key,empName varchar(50),dept int, salary decimal(10,2) check(salary > 1000),address varchar2(50),phNo number);``
<img width="1418" height="57" alt="image" src="https://github.com/user-attachments/assets/a0267048-e8f8-45d0-a2eb-d25c3d7652e2" />

grant select ,insert priviliges
``SQL> grant select,insert,update,delete on employees to Jim;``
<img width="557" height="58" alt="image" src="https://github.com/user-attachments/assets/597c8d7e-6d20-407b-9db0-ac2a366d5342" />

### insert data into table
<img width="752" height="322" alt="image" src="https://github.com/user-attachments/assets/01730803-f925-43d3-b777-89207c937c4c" />

select banner from v$version
<img width="733" height="162" alt="image" src="https://github.com/user-attachments/assets/89e08ad0-ef89-4ce2-9342-72a43107dce8" />

## Pre-Upgrade Checks

### 1. check their invalid object
``@$ORACLE_HOME/rdbms/admin/utlrp.sql``

<img width="462" height="28" alt="image" src="https://github.com/user-attachments/assets/816406f4-4963-462d-9941-ce88ffa270cc" />
If any objects are invalid, they must be recompiled.

``select count(*) from dba_objects where status='INVALID';``
<img width="576" height="105" alt="image" src="https://github.com/user-attachments/assets/e0ddc7ff-cdb7-4cfb-94fa-09712beb0fee" />

### 2. Purge Recycle Bin
``select count(*) from dba_recyclebin;``
``purge dba_recyclebin``
<img width="582" height="242" alt="image" src="https://github.com/user-attachments/assets/d71f370a-b09b-4159-a1f4-1e9f7386ca3b" />

## Our aim is to shift oracle 12c to 19c binary 
<img width="467" height="58" alt="image" src="https://github.com/user-attachments/assets/854cac18-2e59-4d43-8c20-530feb526916" />


# Upgrade Preparation
## Requirements

### Minimum Operating System version 7.7 or above
### Oracle 19c software installed
<img width="495" height="381" alt="image" src="https://github.com/user-attachments/assets/2322ee33-f0e0-4918-9080-6b17b16ef5cd" />


### Make a directory where all log related upgradation will be grenarated: I am making it into u02
cd /u02
mkdir upgrade_to_19c
cd  upgrade_to_19c
pwd
/u02/upgrade_to_19c

<img width="605" height="128" alt="image" src="https://github.com/user-attachments/assets/73c348c0-27b3-4944-8c76-71915ab68f75" />

## AutoUpgrade Utility
### Find the AutoUpgrade JAR file:
``find /u01 -name autoupgr*jar``

<img width="631" height="37" alt="image" src="https://github.com/user-attachments/assets/1194c235-025b-4f59-8fbd-5adaca34187d" />

it will create sample configuration file
java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config
```<img width="1283" height="162" alt="image" src="https://github.com/user-attachments/assets/a78f4a82-e356-4765-af80-a666aa5a9fad" />```

### we have make change in sample configuration file
with the help of autoupgrade utility can multiple databases single with single command
``vi zoho``

<img width="418" height="22" alt="image" src="https://github.com/user-attachments/assets/2e355dd8-dd44-4dc1-85af-73ef9dac2218" />

<img width="771" height="451" alt="image" src="https://github.com/user-attachments/assets/098f8df9-956d-44fe-b1de-166f07a78db5" />


### now run the first mode upgradation Analyze and database should be in up and running mode
``java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho.cfg -mode ANALYZE``

### To view what jab are running using lsj in upg promp
``lsj``

<img width="1317" height="502" alt="image" src="https://github.com/user-attachments/assets/733430e8-7b44-43ba-b031-9bdc551fd821" />
<img width="880" height="183" alt="image" src="https://github.com/user-attachments/assets/db973cf5-be59-4d50-a1f8-a6e3efd712b9" />

### second mode of upgradation FIXUPS
``java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho.cfg -mode FIXUPS``
<img width="1918" height="686" alt="image" src="https://github.com/user-attachments/assets/f6c57efc-1b25-4738-ae07-a3c4919f4a2a" />


### third mode of upgradation DEPLOY
``java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho.cfg -mode DEPLOY``

<img width="1918" height="502" alt="image" src="https://github.com/user-attachments/assets/48d0bf22-a393-4a4c-90e8-7477d7f062db" />
<img width="815" height="408" alt="image" src="https://github.com/user-attachments/assets/f1887d5e-ac20-4b80-838b-34a2c1de1a13" />
<img width="1007" height="662" alt="image" src="https://github.com/user-attachments/assets/f1f9635b-6d08-44a4-9eee-a8488c4cb8cd" />
<img width="891" height="407" alt="image" src="https://github.com/user-attachments/assets/22a53c1d-ca9e-4266-87da-e7e4e3e408e6" />


### To check the changes
<img width="737" height="503" alt="image" src="https://github.com/user-attachments/assets/0dfa64de-b3aa-4d53-ad43-a25d82aeb01c" />

``select version from v$timezone_file;``
<img width="703" height="366" alt="image" src="https://github.com/user-attachments/assets/9d53a470-2c4b-4527-be17-1202a2d7da30" />


``EXEC DBMS_STATS.GATHER_DICTIONARY_STATS;``
<img width="990" height="490" alt="image" src="https://github.com/user-attachments/assets/2174adb1-3f7b-4795-9af7-aabf20b56f75" />

`` select * from v$restore_point;``
<img width="1263" height="220" alt="image" src="https://github.com/user-attachments/assets/f8173292-f35b-455e-83f1-727715395cb4" />

``drop restore point AUTOUPGRADE_221145114461854_ZOHO;``

<img width="546" height="158" alt="image" src="https://github.com/user-attachments/assets/98548e8a-54d9-4782-aadb-cf42fff26d80" />

``show parameter compatible;``

<img width="716" height="120" alt="image" src="https://github.com/user-attachments/assets/1844684c-23b4-4a41-80af-abd15c39eae2" />
alter system set compatible='19.0.0' scope = spfile;
<img width="560" height="66" alt="image" src="https://github.com/user-attachments/assets/43c8f9f1-0e60-4ed2-8ad2-1d2e7cd50fd4" />
<img width="577" height="113" alt="image" src="https://github.com/user-attachments/assets/4428bac6-0c2f-488a-8591-5b0208a86014" />






























