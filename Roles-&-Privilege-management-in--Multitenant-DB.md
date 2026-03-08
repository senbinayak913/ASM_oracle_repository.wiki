# In the Multitenant architecture of Oracle Database (used in Oracle Database 12c and later like Oracle Database 19c), roles and privileges can exist at two levels:

# 1.Common (CDB level)
# 2.Local (PDB level)

# Privileges in Multitenant Database

# Privileges allow a user to perform actions such as:
# 1.System Privilege
# 2.Object Privilege

## 1 common
`` create role c##cd_role container=all;``
<img width="501" height="60" alt="image" src="https://github.com/user-attachments/assets/80df560c-079e-4dbe-bae3-bbb64876bc0c" />

### creating a role and granting it to user
``create role c##cd_role container=all;``
``grant create table to c##cd_role container=all;``
``grant c##cd_role to c##u3 container=all;``

<img width="507" height="213" alt="image" src="https://github.com/user-attachments/assets/be566331-f3c8-4406-90c1-eb997a8e1973" />

``select CON_ID,GRANTEE, ADMIN_OPTION,COMMON from cdb_sys_privs where GRANTEE like 'C##U2';``
<img width="887" height="302" alt="image" src="https://github.com/user-attachments/assets/7a6c71bf-010d-4a61-acab-54b92ae41874" />

### Drop create session to c##u3
``REVOKE CREATE SESSION FROM c##u3 CONTAINER=ALL;``
<img width="488" height="52" alt="image" src="https://github.com/user-attachments/assets/3418631c-bc88-45b6-8d23-214ab87a6fdb" />


## 2. local 

### switch to pdb
``alter session set container=PDB1;``
<img width="416" height="67" alt="image" src="https://github.com/user-attachments/assets/9ff6f457-67ce-415e-b93d-de56755f3952" />

### create role
``create role lo_role;``
<img width="248" height="62" alt="image" src="https://github.com/user-attachments/assets/bdd111f7-4293-4ddb-8d20-6114c08913d2" />


### Grant create table to role
``grant create table to lo_role;``
<img width="332" height="63" alt="image" src="https://github.com/user-attachments/assets/7faa4166-461a-40db-9399-b0f01f4da77e" />


### Grant role to user
``grant lo_role to u1;``
<img width="256" height="65" alt="image" src="https://github.com/user-attachments/assets/f24b137c-c51b-4c35-a7bb-513847459f82" />

### View to show system priviliges
``select * from dba_sys_privs where grantee ='U1';``
<img width="510" height="107" alt="image" src="https://github.com/user-attachments/assets/a14928b4-33e3-41cf-a609-9e3a85216f60" />

``select CON_ID,GRANTEE, ADMIN_OPTION,COMMON from cdb_sys_privs where GRANTEE like 'C##U3';``
<img width="847" height="87" alt="image" src="https://github.com/user-attachments/assets/7f180d1e-aaa3-4c19-ba6e-15d0b75fe24e" />

### Revoke create session to u1
`` REVOKE CREATE SESSION FROM U1;``
<img width="342" height="62" alt="image" src="https://github.com/user-attachments/assets/47c8e9fa-fbc3-48d0-961b-170451930ae0" />




