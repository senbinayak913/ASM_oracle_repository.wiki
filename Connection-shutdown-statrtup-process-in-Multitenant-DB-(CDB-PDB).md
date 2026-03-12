# Startup in Oracle Multitenant (CDB/PDB)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Component | Description
-- | --
CDB (Container Database) | The root container (CDB$ROOT) + optional seed (PDB$SEED) + one or more user PDBs
PDB (Pluggable Database) | A “plug-in” database inside CDB, contains user data & metadata
Seed PDB | Template for creating new PDBs (PDB$SEED)

</body></html><!--EndFragment-->
</body>
</html>


## Check status
``select con_id,name,open_mode from v$pdbs;``
<img width="577" height="122" alt="image" src="https://github.com/user-attachments/assets/0486997c-4e55-4411-8f90-db1c9fe6e3c4" />

## Switch to a PDB
``alter session set container=pdb1;``
<img width="448" height="51" alt="image" src="https://github.com/user-attachments/assets/184ee940-fabd-49b5-a781-609568d6be26" />

## Check status
``select con_id,name,open_mode from v$pdbs;``
<img width="580" height="107" alt="image" src="https://github.com/user-attachments/assets/9f4a86eb-ddba-4a77-bf85-b6ef5837197a" />

## Shutdown specific PDB
``ALTER PLUGGABLE DATABASE pdb1 CLOSE IMMEDIATE;``
<img width="497" height="72" alt="image" src="https://github.com/user-attachments/assets/6f6ff6ed-c530-49bb-b357-63c288d74aff" />

## Switch to a CDB
``alter session set container=CDB$ROOT;``
<img width="392" height="63" alt="image" src="https://github.com/user-attachments/assets/5d8df7db-b3cd-4a29-b797-0ffa62cdfadb" />

## Startup a PDB without restarting CDB
``ALTER PLUGGABLE DATABASE ALL OPEN;``

<img width="387" height="67" alt="image" src="https://github.com/user-attachments/assets/44f0bdc2-1620-459f-a9fb-7c00fd0bfd90" />

## Shutdown CDB


``SHUTDOWN IMMEDIATE;``
<img width="251" height="63" alt="image" src="https://github.com/user-attachments/assets/504b3e70-a6b3-4d1a-a619-78b4a4676770" />









