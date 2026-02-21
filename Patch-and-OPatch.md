How to check last patch version

` [oracle@localhost ~]$ . oraenv
ORACLE_SID = [orcl] ? prod
The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost ~]$ sqlplus sys as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Fri Feb 20 21:59:29 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.`
<img width="802" height="37" alt="image" src="https://github.com/user-attachments/assets/f7ee1687-d837-4945-88a6-af07e3c0d6f7" />

How to check OPatch virsion
`$ORACLE_HOME/OPatch/opatch version`
<img width="577" height="52" alt="image" src="https://github.com/user-attachments/assets/f1724744-099a-41d7-beea-a3b349a9eff2" />

To check when we OPatch applied
`./opatch lsinventory`

`Interim patches (2) :

Patch  29585399     : applied on Thu Apr 18 12:51:33 IST 2019
Unique Patch ID:  22840393
Patch description:  "OCW RELEASE UPDATE 19.3.0.0.0 (29585399)`
<img width="1240" height="711" alt="image" src="https://github.com/user-attachments/assets/a5e85f89-8502-46f7-a2a1-8b666ec33181" />

`Patch  29517242     : applied on Thu Apr 18 12:51:17 IST 2019
Unique Patch ID:  22862832
Patch description:  "Database Release Update : 19.3.0.0.190416 (29517242)"
   Created on 17 Apr 2019, 23:27:10 hrs PST8PDT`
<img width="682" height="170" alt="image" src="https://github.com/user-attachments/assets/49800a3d-fc6b-4cf3-a428-0496dc68af96" />

unzip Patch to u01 from shared file
From root user
<img width="785" height="280" alt="image" src="https://github.com/user-attachments/assets/9fd82d9c-c1c0-422b-8d41-b57a302b43f1" />

From oracle
<img width="530" height="115" alt="image" src="https://github.com/user-attachments/assets/c72a76e0-dfb0-45cc-b5a7-374d206e99f5" />

To check OPatch
`cd $ORACLE_HOME/OPatch
cd ..
 -ltrh | grep OPat
drwxr-x---. 14 oracle oinstall 4.0K Feb 18 23:19 OPatch
pwd`
<img width="601" height="111" alt="image" src="https://github.com/user-attachments/assets/bf78820a-37c3-43ed-8925-b47e88e50176" />

Take backup of old OPatch before upgrading
<img width="467" height="20" alt="image" src="https://github.com/user-attachments/assets/9b3ff5cb-4885-424b-b8c3-2d7f0ee8669f" />

`ls -ltrh | grep OPat`
<img width="545" height="41" alt="image" src="https://github.com/user-attachments/assets/7bc9c4ee-3d10-48d6-92bc-0bc8099dd2e0" />

upziping the OPatch to db_home
<img width="1052" height="50" alt="image" src="https://github.com/user-attachments/assets/b61ce274-6f14-45bc-88f1-d36b1c1a49fa" />
<img width="546" height="62" alt="image" src="https://github.com/user-attachments/assets/8c4b2b77-9fb2-4168-9b94-7250f772eab4" />

we needed to change ownership of root to oracle
<img width="655" height="40" alt="image" src="https://github.com/user-attachments/assets/572bfa0a-084b-47e3-8751-37875de7a42c" />
<img width="542" height="55" alt="image" src="https://github.com/user-attachments/assets/b7c480a7-7084-46fd-8c2b-f1092bed481e" />

Now check OPatch utility got updated or not
`cd OPatch
ls -ltrh 
./opatch version
OPatch Version: 12.2.0.1.30`
<img width="485" height="77" alt="image" src="https://github.com/user-attachments/assets/68a1b2be-1cd6-4162-92a1-ccbb41020507" />
OPatch version updated 12.2.0.1.17 to 12.2.0.1.30

Patch file have multiple subpatch file
<img width="723" height="453" alt="image" src="https://github.com/user-attachments/assets/9bd729a5-5f68-4a54-9150-d51dd0e36157" />

README.html file contains details about patch 

Before applying a patch with OPatch, you should verify the filesystem (mount point) has enough free space.
`df -h /u01`
<img width="533" height="73" alt="image" src="https://github.com/user-attachments/assets/8bd5d1de-363d-4d78-b660-8f650f65c519" />

change the ownership of patch and PatchSearch.xml
<img width="657" height="300" alt="image" src="https://github.com/user-attachments/assets/cad0d0c6-84f3-4609-92db-5d0bf0104a7a" />

set Prerequst - mean where is the location of Patch
`$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir <UNZIPPED_PATH_LOCATION>/33803476/33806152`

before check the location
<img width="826" height="127" alt="image" src="https://github.com/user-attachments/assets/333dd4e6-4fac-40ad-998b-e18fccb68eba" />


if it runs successfully then we can apply patch
`$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33806152`
<img width="1237" height="353" alt="image" src="https://github.com/user-attachments/assets/52345c9d-f65a-4b38-91e2-decda6929963" />

new for sub patch
`$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u01/33859214/33803476/33815596`
<img width="1215" height="347" alt="image" src="https://github.com/user-attachments/assets/0db7de97-a7dd-430a-9f6e-6bb48fefeca9" />

To check we have requried space 
<img width="480" height="25" alt="image" src="https://github.com/user-attachments/assets/7aaa0e48-8885-4ee3-9bc4-c690938fe58f" />

<img width="520" height="311" alt="image" src="https://github.com/user-attachments/assets/0a516a5b-ec1e-4e60-b1b0-ad6e9c9f85f7" />

`$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace phBaseFile /tmp/patch_list_dbhome.txt`
<img width="987" height="381" alt="image" src="https://github.com/user-attachments/assets/3c01d1b6-1cf1-407d-a5c8-1d0088e4dae7" />

if space is no available we add or add disk or clear space
and db and listener shouldn't be up and running while appling patch

<img width="1162" height="83" alt="image" src="https://github.com/user-attachments/assets/8cc6c5db-398c-4ffe-a122-699aa9c5d131" />
<img width="765" height="212" alt="image" src="https://github.com/user-attachments/assets/154d50bc-582e-4fec-b06d-2ad6db268bf0" />
<img width="1217" height="133" alt="image" src="https://github.com/user-attachments/assets/fe6e6d11-67f0-429a-8675-656a536279cd" />

applying patch
`$ORACLE_HOME/OPatch/opatch apply /u01/33859214/33803476/33806152`

<img width="1900" height="655" alt="image" src="https://github.com/user-attachments/assets/2cf05649-1e1c-47de-a7fe-99b87b5a5632" />
<img width="1001" height="260" alt="image" src="https://github.com/user-attachments/assets/873829ab-f796-4963-8eed-a394cc17c677" />

To check patch successfully applied to the system or not
`/u01/app/oracle/product/19c/dbhome_1/OPatch/opatch lsinv|grep desc`
<img width="822" height="73" alt="image" src="https://github.com/user-attachments/assets/15582d08-d176-45f9-95aa-b0ca27465232" />

<img width="1565" height="177" alt="image" src="https://github.com/user-attachments/assets/9c255d4b-cd96-4263-8012-cb64670a685a" />


Then run varbase
<img width="1586" height="147" alt="image" src="https://github.com/user-attachments/assets/0fe9e8b1-13f4-48c7-9373-5b9ba9af1ede" />
<img width="857" height="332" alt="image" src="https://github.com/user-attachments/assets/a1905958-3ca6-43e9-97d0-1121bbd4cd29" />

run utlrp
<img width="738" height="307" alt="image" src="https://github.com/user-attachments/assets/40917459-b3ce-4114-b4e5-b47fefd0140f" />





















