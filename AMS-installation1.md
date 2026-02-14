## Prerequisites

### install the below packages

<img width="587" height="23" alt="image" src="https://github.com/user-attachments/assets/0d682499-5815-454f-a19a-2ae9472cc7b7" />
<img width="413" height="31" alt="image" src="https://github.com/user-attachments/assets/673f101b-0b17-4897-843d-387a2a4f3105" />
<img width="447" height="23" alt="image" src="https://github.com/user-attachments/assets/e2eedcc4-29d4-4f89-8e60-256d95e6be60" />

### Add below OS groups
<img width="413" height="76" alt="image" src="https://github.com/user-attachments/assets/40c51c27-5da2-4713-9947-027d5015e643" />

### Addasmdba as secondary group to Oracle user
<img width="423" height="18" alt="image" src="https://github.com/user-attachments/assets/41160fa2-a7c7-4e35-9d95-742b26b96d8d" />

### Create Grid User
<img width="825" height="27" alt="image" src="https://github.com/user-attachments/assets/c7d64373-9201-4273-9429-17cf5845bce4" />

### Change the password for Oracle and Grid user
<img width="587" height="232" alt="image" src="https://github.com/user-attachments/assets/d2e9975c-851a-4cd3-9db4-1b7cf5121f67" />

### Create the Directories for Oracle Database installation
<img width="597" height="72" alt="image" src="https://github.com/user-attachments/assets/13dc118b-2d8e-4147-b7c1-9fa7f469000c" />

### Create the Directories for Oracle Grid installation
<img width="582" height="127" alt="image" src="https://github.com/user-attachments/assets/ba38e916-3c02-4983-9a1e-b166a5de4472" />

### Configure Oracle ASM
<img width="642" height="267" alt="image" src="https://github.com/user-attachments/assets/3e9d76d3-7d48-4d25-82ab-5a63e98dc376" />

### Load / initiate Oracle ASM
<img width="526" height="106" alt="image" src="https://github.com/user-attachments/assets/b1451c38-ce0d-4a72-b9fa-1d81832f31a7" />

### Add 30GB  Harddisk
<img width="1657" height="917" alt="image" src="https://github.com/user-attachments/assets/208ea0d2-19c0-42bf-9b66-83c389590a27" />
<img width="962" height="582" alt="image" src="https://github.com/user-attachments/assets/c357523a-b353-442e-bc7c-54e2fb41fe9f" />
<img width="697" height="141" alt="image" src="https://github.com/user-attachments/assets/a10bc7d6-a4ef-40d3-870b-f67802d4e36b" />

### Start virtual machine and login as root user to format the newly added disk
<img width="737" height="571" alt="image" src="https://github.com/user-attachments/assets/4d4f00d4-a826-420c-a549-4b7ada48a2ec" />

### In the above output the/dev/sdb is not yet formatted. Let's create 3 partitions on sdb
<img width="857" height="660" alt="image" src="https://github.com/user-attachments/assets/e3d23639-28ef-4232-b894-9a4c0d2111f7" />
<img width="717" height="347" alt="image" src="https://github.com/user-attachments/assets/a70b9a59-94b9-46c2-abe9-ef08d25eb94a" />

### Create separate ASM Disk for each partition
<img width="523" height="181" alt="image" src="https://github.com/user-attachments/assets/ec8aa711-ba32-4b89-b6db-76adb88af6db" />

### To check asm disks
<img width="476" height="150" alt="image" src="https://github.com/user-attachments/assets/6a176b30-90b2-4e25-bc48-3788dd8a39fa" />

## From grid user
## Install Grid Software
### Edit Grid user Bash_Profile but take .bash_profile backup before editing it

<img width="547" height="68" alt="image" src="https://github.com/user-attachments/assets/50f3e90b-0fa8-45b4-9dd7-ee942be6f219" />
<img width="647" height="350" alt="image" src="https://github.com/user-attachments/assets/46e3397f-5e59-4dd8-8f10-a74af8111d1c" />

### Save and close vi editor. Execute the bash profile and check the environment variables
<img width="502" height="133" alt="image" src="https://github.com/user-attachments/assets/d3557b88-4211-4c73-a61d-7373156e743a" />

## From Root
<img width="772" height="213" alt="image" src="https://github.com/user-attachments/assets/891f737f-1960-4d81-9e46-f952e89255da" />

### Unzip 19c grid software under grid home 
<img width="755" height="46" alt="image" src="https://github.com/user-attachments/assets/460c8655-2d9b-4781-8baf-08c4695687a4" />
<img width="587" height="27" alt="image" src="https://github.com/user-attachments/assets/5bc45693-85fb-444b-a917-15282e64ce59" />

## Grid User
###  Start the gridSetup.sh which will install grid software
<img width="530" height="56" alt="image" src="https://github.com/user-attachments/assets/a6ad2578-aeb7-4b7a-a9ab-d94c46dccf2b" />
<img width="791" height="596" alt="image" src="https://github.com/user-attachments/assets/87437a37-eeec-4df7-a799-e2ed5941a865" />
<img width="792" height="601" alt="image" src="https://github.com/user-attachments/assets/73dd5fda-6722-4361-995f-7370dc64609d" />
<img width="786" height="597" alt="image" src="https://github.com/user-attachments/assets/f8b7a6f9-7ca1-4f6b-aee2-cd0de8353c83" />
<img width="787" height="597" alt="image" src="https://github.com/user-attachments/assets/584d4045-54ec-4449-9eec-6dc15ecd295e" />
<img width="787" height="602" alt="image" src="https://github.com/user-attachments/assets/ff1fbc4d-f0ac-421a-8bae-c4e43730fb56" />
<img width="795" height="602" alt="image" src="https://github.com/user-attachments/assets/fce1c096-9323-48ad-845d-715b1434cd3f" />
<img width="796" height="603" alt="image" src="https://github.com/user-attachments/assets/3bbe8c42-66f8-4701-ad4f-0269da31d01d" />
<img width="791" height="606" alt="image" src="https://github.com/user-attachments/assets/21a6a125-d529-4181-95c0-5bab108227ca" />
<img width="791" height="600" alt="image" src="https://github.com/user-attachments/assets/2f7f63bd-d75c-44cd-9489-3117d669139f" />
<img width="785" height="595" alt="image" src="https://github.com/user-attachments/assets/845cb444-5be4-4f8f-97aa-082d78ec0c3c" />
<img width="788" height="601" alt="image" src="https://github.com/user-attachments/assets/71433021-8718-40ef-9757-9f84bab4248b" />
<img width="797" height="652" alt="image" src="https://github.com/user-attachments/assets/c93b1aee-3e27-4d78-824a-2c68c5ebcab2" />
<img width="980" height="53" alt="image" src="https://github.com/user-attachments/assets/b5c515f2-f5a5-4de4-a399-12481e4e0502" />
<img width="797" height="606" alt="image" src="https://github.com/user-attachments/assets/a42a1df2-e2e9-4ab1-8098-75321367ffc0" />
<img width="795" height="602" alt="image" src="https://github.com/user-attachments/assets/1383f782-01a7-4e86-ae17-1fea37fdbc2d" />
<img width="797" height="606" alt="image" src="https://github.com/user-attachments/assets/33b7406a-bb5d-4667-bfea-32af17a1c079" />
<img width="1041" height="752" alt="image" src="https://github.com/user-attachments/assets/994e30ed-4690-45e8-bb05-318cccef1d5a" />
<img width="800" height="607" alt="image" src="https://github.com/user-attachments/assets/debe7a46-95ae-41b3-883e-5aad93bd7466" />

### Configure ASM Diskgroups
### The grid installer allows you to only create one diskgroup (DATA). We need to start the asmca utility in order to create DATA and FRA diskgroup which are required for database installation. Click on Create

<img width="370" height="87" alt="image" src="https://github.com/user-attachments/assets/d3a1521e-d13c-4e64-8e9e-f7b515c9b9c8" />
<img width="946" height="600" alt="image" src="https://github.com/user-attachments/assets/7439a91e-a659-4f7b-907d-d91df7df8aef" />
<img width="947" height="595" alt="image" src="https://github.com/user-attachments/assets/53979610-77b8-41aa-abd2-e33cd73fe69a" />
<img width="947" height="596" alt="image" src="https://github.com/user-attachments/assets/3ee8c803-d382-469a-86aa-c568c9d38620" />
<img width="946" height="602" alt="image" src="https://github.com/user-attachments/assets/42f1f27e-ca18-4290-a70a-5f9fa957e3d1" />
<img width="945" height="602" alt="image" src="https://github.com/user-attachments/assets/654d2e06-e85b-4b16-93ec-de16b68d9687" />

## Install Oracle Software
### Edit Oracle user bash profile and put below
### From oracle user

<img width="526" height="96" alt="image" src="https://github.com/user-attachments/assets/c833cd3f-2b46-4b05-9639-7b3f7166dce2" />
<img width="863" height="781" alt="image" src="https://github.com/user-attachments/assets/73e45c81-033a-4807-bb0d-386d3042f4d4" />

### Execute the Bash_Profile

<img width="530" height="145" alt="image" src="https://github.com/user-attachments/assets/12ebce7f-0398-47fb-a0b2-047698430813" />

## From Root user
### Unzip the Oracle software
<img width="587" height="202" alt="image" src="https://github.com/user-attachments/assets/73e6650f-9116-4ead-9ddb-ac921e6a4310" />
<img width="745" height="26" alt="image" src="https://github.com/user-attachments/assets/31156d89-572d-42d9-829b-b90708512179" />
<img width="605" height="22" alt="image" src="https://github.com/user-attachments/assets/a071f25e-e0a9-4ac6-90d6-c6c86fda15ff" />

<img width="402" height="101" alt="image" src="https://github.com/user-attachments/assets/a2130d65-f141-47fd-a2f4-0274b86ef788" />
<img width="881" height="272" alt="image" src="https://github.com/user-attachments/assets/ec3afea2-a719-4b38-b03e-763dcc7e7301" />


## From Oracle user
### Start the runinstaller
<img width="568" height="76" alt="image" src="https://github.com/user-attachments/assets/cfcd7958-e576-4261-9d5a-048700760574" />
<img width="800" height="603" alt="image" src="https://github.com/user-attachments/assets/6001d5d5-8d09-4478-a72a-043ac3fc10fc" />
<img width="797" height="610" alt="image" src="https://github.com/user-attachments/assets/0599c852-8b52-46e3-989a-ee916be91856" />
<img width="790" height="603" alt="image" src="https://github.com/user-attachments/assets/57394c43-9062-445a-9a9c-d6d0f04f4332" />
<img width="792" height="606" alt="image" src="https://github.com/user-attachments/assets/4e028b3a-babf-47c0-a7d1-305eb327d345" />
<img width="797" height="601" alt="image" src="https://github.com/user-attachments/assets/ce63da32-cb1e-45b7-9d2e-d1f741f020ab" />
<img width="792" height="606" alt="image" src="https://github.com/user-attachments/assets/b1ab9b8e-f43c-4a48-b3a0-be09865698dd" />
<img width="796" height="606" alt="image" src="https://github.com/user-attachments/assets/81c852ba-296c-4301-bea5-e559b66a77cf" />
<img width="800" height="605" alt="image" src="https://github.com/user-attachments/assets/f29a989a-42b4-4844-9025-d387d2d7a1ea" />
<img width="792" height="602" alt="image" src="https://github.com/user-attachments/assets/73681e96-2a3e-4162-86a1-5233dfb23e2c" />
<img width="797" height="597" alt="image" src="https://github.com/user-attachments/assets/f086a0fd-6913-4450-99ce-c4acf66d3c95" />
<img width="798" height="606" alt="image" src="https://github.com/user-attachments/assets/34d17eb1-9053-4f07-955c-187fb3fd58c3" />
<img width="790" height="602" alt="image" src="https://github.com/user-attachments/assets/07a936a6-3aa0-40a1-820f-9d512de1bb91" />
<img width="798" height="597" alt="image" src="https://github.com/user-attachments/assets/d7f131aa-96b5-4ed2-8409-7f4e49218da9" />
<img width="796" height="593" alt="image" src="https://github.com/user-attachments/assets/211d8751-3823-4bba-b6e1-3165d1b84a67" />
<img width="801" height="602" alt="image" src="https://github.com/user-attachments/assets/fb47c61a-6ea7-4b42-9a66-5f814481a7f1" />
<img width="796" height="601" alt="image" src="https://github.com/user-attachments/assets/bee35c60-7fb7-4c9f-81da-7be4e3cc2dcd" />
<img width="1422" height="598" alt="image" src="https://github.com/user-attachments/assets/9ae335a3-4912-4898-82d1-3ec1580e196e" />
<img width="1422" height="598" alt="image" src="https://github.com/user-attachments/assets/483f5c43-3ade-4499-aa59-0de65a8825b1" />
<img width="1085" height="570" alt="image" src="https://github.com/user-attachments/assets/b4f1686a-7863-41b5-bf82-865c993e4524" />




















/u01/app/grid/product/19c/grid_home
cd /u01/app/oracle/product/19c/dbhome_1/






