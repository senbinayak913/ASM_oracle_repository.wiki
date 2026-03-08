In a Multitenant architecture of Oracle Database (used in Oracle Database 12c and later like Oracle Database 19c), databases are organized as:

CDB (Container Database) → main database
PDB (Pluggable Databases) → individual databases inside CDB

User management in this architecture has two types of users:

1.Common Users
2.Local Users

Common Users

A Common User exists in all containers (CDB root + every PDB).

Characteristics

Created in CDB$ROOT

Accessible in all PDBs

Username must start with c##

Create Common a User
``create user c##u2 identified by oracle account unlock;``
<img width="556" height="73" alt="image" src="https://github.com/user-attachments/assets/6fe1b8b3-bc64-4975-ad0f-f3be06e2af1a" />

granting create session
``grant create session to c##u2``;

Creating a common user which is accessible to all pdbs (container=all)
create user c##u3 identified by oracle account unlock container=all;
<img width="675" height="80" alt="image" src="https://github.com/user-attachments/assets/44828d63-bc54-4d9a-bcec-9e24c85465ce" />

granting create session
<img width="518" height="75" alt="image" src="https://github.com/user-attachments/assets/f3e957ed-8ee6-4a0e-81db-a00e6b926ca4" />
