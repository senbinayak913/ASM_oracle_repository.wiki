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







