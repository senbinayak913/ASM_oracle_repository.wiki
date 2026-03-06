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



