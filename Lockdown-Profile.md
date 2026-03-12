# In Oracle Database, a Lockdown Profile is a security feature (introduced in Oracle Database 12c Release 2) used mainly in multitenant environments to restrict certain database capabilities for users or pluggable databases (PDBs).

It allows administrators to disable specific SQL statements, packages, features, or options to prevent misuse or enforce security policies.

## 1. What is Lockdown Profile?

A Lockdown Profile is a set of restrictions applied to a PDB that limits access to:

Certain SQL statements

Certain PL/SQL packages

Certain database features

Certain initialization parameters

It is mostly used in cloud / shared database environments where multiple users or applications share the same Container Database (CDB).

## ## 2. Why Lockdown Profiles are Used

Main purposes:

Security

Prevent dangerous operations like ALTER SYSTEM.

Control

Restrict users from changing parameters.

Cloud Isolation

Limit PDB capabilities in multi-tenant architecture.

Compliance

Enforce company security rules.

Example restrictions:

Disable ALTER SYSTEM

Disable UTL_FILE

Disable NETWORK_ACCESS

## ## 3. Architecture Context

Lockdown profiles are used in the Multitenant Architecture of Oracle.

Components:

CDB (Container Database)

PDB (Pluggable Database)

Lockdown Profile

The profile is created in CDB and assigned to a PDB.

## Pratical

### Create Lockdown Profile
``create lockdown profile Metropolis;``
<img width="572" height="70" alt="image" src="https://github.com/user-attachments/assets/1a8ce2c6-2cca-41a5-b844-0f9e4394e4cf" />

``select * from dba_lockdown_profiles where PROFILE_NAME like 'METROPOLIS';``
<img width="755" height="415" alt="image" src="https://github.com/user-attachments/assets/4d0e6704-eab8-45dc-a1ea-d45ea3ad92bc" />

### Disable ALTER SYSTEM
``alter lockdown profile Metropolis disable statement =('ALTER SYSTEM');``
<img width="721" height="67" alt="image" src="https://github.com/user-attachments/assets/31aa8fdd-b902-4ec3-9861-2f22c49bdb71" />

### Disable Network Access Package
`` alter lockdown profile Metropolis disable feature = ('NETWORK_ACCESS');``

<img width="697" height="72" alt="image" src="https://github.com/user-attachments/assets/2da14987-4555-4054-a946-43b9579a86a4" />

### Disable UTL_FILE Package
``alter lockdown profile Metropolis disable feature = ('UTL_FILE'); ``

<img width="688" height="70" alt="image" src="https://github.com/user-attachments/assets/645bdb10-e0c0-4422-a89a-e6eb8758a008" />

### Apply Lockdown Profile to PDB

Switch container
``alter session set container = PDB1; ``
<img width="588" height="170" alt="image" src="https://github.com/user-attachments/assets/d821954a-875a-4ad1-81b2-f3a25cdeb6b8" />

alter system set open_cursors = 500;



``alter session set container = CDB$ROOT;``
<img width="421" height="63" alt="image" src="https://github.com/user-attachments/assets/5d017ff0-21a5-4875-be52-a487bf4c9a5d" />

### ### Dropping a Lockdown Profile
``drop lockdown profile METROPOLIS;``
<img width="357" height="70" alt="image" src="https://github.com/user-attachments/assets/b544c3eb-deb4-4635-a58a-95214e62068d" />


