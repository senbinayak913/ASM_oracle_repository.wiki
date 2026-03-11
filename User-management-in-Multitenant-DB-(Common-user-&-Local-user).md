# # In a Multitenant architecture of Oracle Database (used in Oracle Database 12c and later like Oracle Database 19c), databases are organized as:

## ## CDB (Container Database) → main database
## ## PDB (Pluggable Databases) → individual databases inside CDB

## ## User management in this architecture has two types of users:

## ## 1.Common Users
## ## 2.Local Users

## ## Common Users

### ### A Common User exists in all containers (CDB root + every PDB).

### ### Characteristics

### ### Created in CDB$ROOT

### ### Accessible in all PDBs

### ### Username must start with c##

### ### Create Common a User
``create user c##u2 identified by oracle account unlock;``
<img width="556" height="73" alt="image" src="https://github.com/user-attachments/assets/6fe1b8b3-bc64-4975-ad0f-f3be06e2af1a" />

### ### granting create session
``grant create session to c##u2``;
<img width="402" height="66" alt="image" src="https://github.com/user-attachments/assets/facb6ee6-5014-4e40-866b-3b1c39544a74" />


### ### Creating a common user which is accessible to all pdbs (container=all)
create user c##u3 identified by oracle account unlock container=all;
<img width="675" height="80" alt="image" src="https://github.com/user-attachments/assets/44828d63-bc54-4d9a-bcec-9e24c85465ce" />

### ### granting create session
<img width="518" height="75" alt="image" src="https://github.com/user-attachments/assets/f3e957ed-8ee6-4a0e-81db-a00e6b926ca4" />

## ## 2.Local Users

### ### A Local User exists only in one PDB.

### ### Characteristics

### ### Created inside a specific PDB

### ### Cannot be accessed from other PDBs

### ### No C## prefix required

### ### Switch to pdbs
``alter session set container=PDB1;``
<img width="473" height="77" alt="image" src="https://github.com/user-attachments/assets/970d130d-cdc4-47fb-9988-eb720cab1adf" />

### ### Create Local User
``create user u1 identified by oracle account unlock;``

<img width="532" height="65" alt="image" src="https://github.com/user-attachments/assets/0ae0a152-475c-47f4-ab89-f024454a4c21" />

### ### granting create session
<img width="327" height="68" alt="image" src="https://github.com/user-attachments/assets/d98d1b6b-6161-4d4e-b874-3f281c975862" />


### ### Viewing common user

### ### switching to cdb
``alter session set container=CDB$ROOT;``
<img width="393" height="78" alt="image" src="https://github.com/user-attachments/assets/6733e437-9bba-4525-9475-d77f577a71f8" />

### ### Just filtering two common used I created
``select username from cdb_users where username IN ('C##U2','C##U3');``
<img width="723" height="108" alt="image" src="https://github.com/user-attachments/assets/d206fde5-328c-4d63-b7ff-64eb081e2647" />

### ### To view all the common users 
```select username,common from dba_users;```
<img width="368" height="385" alt="image" src="https://github.com/user-attachments/assets/5d2fef87-bf52-4168-baac-c2eb48a372f9" />

### ### viewing local user

### ### switching to cbd
``alter session set container=PDB1;``
<img width="522" height="80" alt="image" src="https://github.com/user-attachments/assets/b56961c2-b579-40f3-be12-e490b809f083" />

### ### viewing local user
<img width="678" height="388" alt="image" src="https://github.com/user-attachments/assets/5a7a68e8-5dcc-4767-afed-7283ea4cecff" />


