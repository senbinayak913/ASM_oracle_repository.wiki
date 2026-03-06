First we creating a user called Jim

``SQL> create user Jim identified by gordon account unlock;``
``SQL> grant create session , create table to Jim;``

<img width="556" height="128" alt="image" src="https://github.com/user-attachments/assets/35d16e65-ae02-46cf-a98b-c852d71fa0c5" />
createing employees table on Jim schema

``create table employees (empId int primary key,empName varchar(50),dept int, salary decimal(10,2) check(salary > 1000),address varchar2(50),phNo number);``
<img width="1418" height="57" alt="image" src="https://github.com/user-attachments/assets/a0267048-e8f8-45d0-a2eb-d25c3d7652e2" />

grant select ,insert priviliges
``SQL> grant select,insert,update,delete on employees to Jim;``
<img width="557" height="58" alt="image" src="https://github.com/user-attachments/assets/597c8d7e-6d20-407b-9db0-ac2a366d5342" />

insert data into table
<img width="752" height="322" alt="image" src="https://github.com/user-attachments/assets/01730803-f925-43d3-b777-89207c937c4c" />

select banner from v$version
<img width="733" height="162" alt="image" src="https://github.com/user-attachments/assets/89e08ad0-ef89-4ce2-9342-72a43107dce8" />

Prequesit check
1. check their invalid object
``@$ORACLE_HOME/rdbms/admin/utlrp.sql``
<img width="462" height="28" alt="image" src="https://github.com/user-attachments/assets/816406f4-4963-462d-9941-ce88ffa270cc" />
if their is a invalid object we needed to valid it

``select count(*) from dba_objects where status='INVALID';``
<img width="576" height="105" alt="image" src="https://github.com/user-attachments/assets/e0ddc7ff-cdb7-4cfb-94fa-09712beb0fee" />

2. Purge the recylce bin
``select count(*) from dba_recyclebin;``
``purge dba_recyclebin``
<img width="582" height="242" alt="image" src="https://github.com/user-attachments/assets/d71f370a-b09b-4159-a1f4-1e9f7386ca3b" />

Our aim is to shift oracle 12c to 19c binari 
<img width="467" height="58" alt="image" src="https://github.com/user-attachments/assets/854cac18-2e59-4d43-8c20-530feb526916" />


os should above 7.9 and atlest oracle 19c software should be installed
<img width="495" height="381" alt="image" src="https://github.com/user-attachments/assets/2322ee33-f0e0-4918-9080-6b17b16ef5cd" />

















