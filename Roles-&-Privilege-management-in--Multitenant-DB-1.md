# Privilege Management:

## Privilege management has been classified into 2 sub divisions. They are:
## 1) Grants
## 2) Roles 
## Grants:
## oracle12c have two variant of grants.
## They are:

## 1) Common grants
## 2) Local grants
## Common grants:

## Common grants will be only applicable for particular user present in both CDB & PDB as well.

### Check Current Container
### First check whether you are in CDB root or PDB.

``SHOW CON_NAME``
``ALTER SESSION SET CONTAINER = CDB$ROOT;``

<img width="542" height="110" alt="image" src="https://github.com/user-attachments/assets/ce081b92-b545-492f-a8e0-24683d4e7721" />

### Create a Common User

### Common users must start with C##.
### Grant basic privilege:
``create user c##Con_user identified by ora123;``
``grant create session to c##Con_user;``
<img width="467" height="35" alt="image" src="https://github.com/user-attachments/assets/c81e900c-742f-4e2b-a655-502f79c20e87" />

### Now check privileges

``select CON_ID,GRANTEE,PRIVILEGE,COMMON from cdb_sys_privs where GRANTEE='C##CON_USER';``
<img width="922" height="92" alt="image" src="https://github.com/user-attachments/assets/1ca0ecbd-ab2d-47f9-be08-c8add2d48893" />

### Grant a Common Privilege
### Now grant using CONTAINER=ALL

``grant create session to c##Con_user container=all;``
<img width="506" height="22" alt="image" src="https://github.com/user-attachments/assets/b4ab6c0f-147f-4cb3-81de-d9babef22cf7" />

### Check again
``select CON_ID,GRANTEE,PRIVILEGE,COMMON from cdb_sys_privs where GRANTEE='C##CON_USER';``
<img width="915" height="127" alt="image" src="https://github.com/user-attachments/assets/4de026ba-6e1e-4410-8e69-55984b9fb05e" />

## Switch to a PDB
### Check available PDBs

<img width="631" height="112" alt="image" src="https://github.com/user-attachments/assets/8b026c54-2f3e-44c7-abe6-aaa63ceb576c" />

### Switch to a PDB
<img width="381" height="106" alt="image" src="https://github.com/user-attachments/assets/47382d1b-f833-4399-bb6c-2aa64552c9d3" />

### Test Revoke of Common Grant

### Try to revoke privilege from the PDB

<img width="687" height="101" alt="image" src="https://github.com/user-attachments/assets/d6bb7ef8-2beb-447a-bd62-e402797a9c10" />

Reason: Common grants can only be revoked from CDB root.

### Demonstrate Local Grant

### Still inside the PDB
### Now check privileges

<img width="928" height="127" alt="image" src="https://github.com/user-attachments/assets/2a6d1242-d5a6-44ee-ac44-567ef260cd9b" />

### Revoke Local Grant

### Local grants can be revoked from the same PDB

``revoke create table from C##CON_USER;``
``select CON_ID,GRANTEE,PRIVILEGE,COMMON from cdb_sys_privs where GRANTEE='C##CON_USER';``

<img width="956" height="110" alt="image" src="https://github.com/user-attachments/assets/5259e37a-8e53-42e0-9924-f36c8fbb7dea" />
Now the local privilege disappears

### Revoke Common Grant Properly
### Switch back to root

<img width="993" height="222" alt="image" src="https://github.com/user-attachments/assets/1b1c3a3b-5d44-4ede-b22a-8f7ceac24367" />
Now the privilege disappears from all PDBs



