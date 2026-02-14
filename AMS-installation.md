Step1 .Prerequisites
<img width="623" height="26" alt="image" src="https://github.com/user-attachments/assets/5601e7d5-b3e5-444b-936f-01f25f6cc3a2" />
<img width="408" height="26" alt="image" src="https://github.com/user-attachments/assets/5654bbca-d918-4118-9591-4a17dfefdda1" />
<img width="458" height="22" alt="image" src="https://github.com/user-attachments/assets/c75f0110-81c9-49ab-9576-1981a42e1a5b" />

Add below OS groups
<img width="431" height="72" alt="image" src="https://github.com/user-attachments/assets/8ad5fb84-9534-46e3-9a1d-09b22500cf5d" />

Addasmdba as secondary group to Oracle user
<img width="436" height="22" alt="image" src="https://github.com/user-attachments/assets/50490ff8-1197-44e7-8060-f045f2eef778" />

Create Grid User
<img width="827" height="18" alt="image" src="https://github.com/user-attachments/assets/13fb0442-6bbd-4597-bd54-2945db8d4f7e" />

Change the password for Oracle and Grid user
<img width="825" height="253" alt="image" src="https://github.com/user-attachments/assets/7e74bc96-98e0-4212-bc65-cec9c0c448a5" />

Create the Directories for Oracle Database installation
<img width="760" height="20" alt="image" src="https://github.com/user-attachments/assets/d6493cac-2357-40c5-86db-9139e88e321a" />

##Grid
Start the gridSetup.sh which will install grid software
<img width="1265" height="297" alt="image" src="https://github.com/user-attachments/assets/32bc4e5f-b41b-497e-b668-45fdbf130d6b" />


<img width="623" height="58" alt="image" src="https://github.com/user-attachments/assets/114a8f1d-a972-4703-8c2c-425edca2409e" />

Create the Directories for Oracle Grid installation
<img width="610" height="107" alt="image" src="https://github.com/user-attachments/assets/96953cc3-2317-48e2-bdc5-ddb405b82546" />

Step2. Configure Oracle ASM

Let us configure Oracle ASM
<img width="628" height="246" alt="image" src="https://github.com/user-attachments/assets/942c3f06-1f63-44c2-975a-a2ccd0d3bc42" />

Load / initiate Oracle ASM
<img width="526" height="90" alt="image" src="https://github.com/user-attachments/assets/60376003-f29a-4ca5-a5aa-442c1d745744" />

Add new disk group 30gb
<img width="942" height="785" alt="image" src="https://github.com/user-attachments/assets/6542dd68-47e7-4f2a-b64e-933f34db36c7" />
<img width="1353" height="355" alt="image" src="https://github.com/user-attachments/assets/8d980f1e-a8f3-4332-921a-c05fc132e067" />

Start virtual machine and login as root user to format the newly added disk
<img width="677" height="572" alt="image" src="https://github.com/user-attachments/assets/c6abe5b1-29f8-449e-8e6d-60b2f8758319" />

In the above output the/dev/sdb is not yet formatted. Let's create 3 partitions on sdb
<img width="706" height="686" alt="image" src="https://github.com/user-attachments/assets/7937d081-dfff-4909-ae40-2dd44747a3be" />

step3. Create separate ASM Disk for each partition
<img width="545" height="232" alt="image" src="https://github.com/user-attachments/assets/3b3dd981-05cb-42c2-b098-fa5748232c94" />


Step4. Install Grid Software
Edit Grid user Bash_Profile but take .bash_profile backup before editing it

From grid user

<img width="501" height="55" alt="image" src="https://github.com/user-attachments/assets/d2f33121-ab0b-4bbe-b810-ec18e9594d94" />
<img width="332" height="21" alt="image" src="https://github.com/user-attachments/assets/6f4f5b86-5ab3-492c-ac98-3f9ab80c47a6" />

<img width="626" height="341" alt="image" src="https://github.com/user-attachments/assets/e6723cd9-155f-415d-977c-77bc92c5f1c3" />

Save and close vi editor. Execute the bash profile and check the environment variables
<img width="601" height="132" alt="image" src="https://github.com/user-attachments/assets/a9402949-afe9-4299-a330-ad32d6570435" />

From Root
<img width="670" height="371" alt="image" src="https://github.com/user-attachments/assets/93f203aa-a614-4dfd-9327-0ccbe26406dc" />

Unzip 19c grid software under grid home 



from grid user
<img width="477" height="51" alt="image" src="https://github.com/user-attachments/assets/1aa0370f-a577-4030-a7a6-8837bc1135bd" />
<img width="767" height="586" alt="image" src="https://github.com/user-attachments/assets/f8fcf141-883c-4b9d-9b86-2993ce46aa54" />
<img width="793" height="598" alt="image" src="https://github.com/user-attachments/assets/c7f134a8-4299-4e43-af86-782ee87c2aeb" />
<img width="797" height="602" alt="image" src="https://github.com/user-attachments/assets/e7c31a09-e474-4171-9889-c0499c45e42b" />
<img width="796" height="607" alt="image" src="https://github.com/user-attachments/assets/b0454bce-cadd-4df1-bfd7-b0fd554383fc" />
<img width="797" height="606" alt="image" src="https://github.com/user-attachments/assets/08271e70-9d91-4acc-a992-e1ba0ba1a2b2" />
<img width="795" height="603" alt="image" src="https://github.com/user-attachments/assets/dd1df940-4e99-4dfc-aa8a-693e3ac2c43f" />
<img width="797" height="597" alt="image" src="https://github.com/user-attachments/assets/aeb5244c-16dd-4bd0-b457-2527332c92b2" />
<img width="793" height="602" alt="image" src="https://github.com/user-attachments/assets/998a1781-1068-4a04-8a7e-e22cf18579e1" />
<img width="792" height="602" alt="image" src="https://github.com/user-attachments/assets/f4200a95-d45d-4d5a-a35d-22344526f00c" />
<img width="792" height="602" alt="image" src="https://github.com/user-attachments/assets/537bd241-5178-444b-9d27-b2ca13cd4f19" />
<img width="922" height="66" alt="image" src="https://github.com/user-attachments/assets/e323efc8-d2a2-46ff-a85a-e6db8a47b220" />
<img width="798" height="606" alt="image" src="https://github.com/user-attachments/assets/2856fdec-1550-4663-b356-8f0e91807c91" />
<img width="790" height="603" alt="image" src="https://github.com/user-attachments/assets/42cc0209-0ed0-412b-850c-b89185c84d68" />
<img width="798" height="612" alt="image" src="https://github.com/user-attachments/assets/d820e53d-642e-4abf-aabe-ae573d52785d" />
<img width="513" height="62" alt="image" src="https://github.com/user-attachments/assets/490bfaae-f3ae-4427-9eff-07842e14b8c6" />
<img width="1083" height="742" alt="image" src="https://github.com/user-attachments/assets/4b76e9aa-94dd-41e7-953e-cc69a443b6e2" />
<img width="792" height="602" alt="image" src="https://github.com/user-attachments/assets/31fff541-7a6b-4927-a82f-e000eef276ce" />

Configure ASM Diskgroups
The grid installer allows you to only create one diskgroup (DATA). We need to start the asmca utility in order to create DATA and FRA diskgroup which are required for database installation. Click on Create
<img width="1566" height="591" alt="image" src="https://github.com/user-attachments/assets/7778449a-106e-4590-895d-c7b1b54ffc13" />
<img width="947" height="592" alt="image" src="https://github.com/user-attachments/assets/f321ecfc-daf9-4a93-b4d3-2f6a8ebdfeed" />
<img width="943" height="597" alt="image" src="https://github.com/user-attachments/assets/54bc6dd6-55d7-4a1f-863c-4299ca3847ca" />
<img width="943" height="597" alt="image" src="https://github.com/user-attachments/assets/5f440aa2-0793-4091-9cbd-083f419ed9ff" />
<img width="942" height="607" alt="image" src="https://github.com/user-attachments/assets/a5b976f5-3e3b-4fd4-b49f-7e7c969222ce" />

Install Oracle Software

Edit Oracle user bash profile and put below
From oracle user
<img width="522" height="163" alt="image" src="https://github.com/user-attachments/assets/0abe55cc-84d7-4360-80a4-6457064733fd" />
<img width="860" height="588" alt="image" src="https://github.com/user-attachments/assets/633e9ad1-7184-430b-8869-8fa8235ad784" />

Execute the Bash_Profile
<img width="493" height="195" alt="image" src="https://github.com/user-attachments/assets/c7df9dd2-a075-40bf-96d3-f3d95372da86" />

From Root
<img width="1270" height="352" alt="image" src="https://github.com/user-attachments/assets/d9fac7e9-7905-4e60-9a29-00769f70245c" />
<img width="603" height="32" alt="image" src="https://github.com/user-attachments/assets/b79832f8-ab77-48d4-b14d-4bb9315af7c9" />

<img width="457" height="27" alt="image" src="https://github.com/user-attachments/assets/cc91cdc4-7f05-4757-9af1-d2d1363a0ddd" />
<img width="792" height="237" alt="image" src="https://github.com/user-attachments/assets/f45633f1-f4c8-4cae-8ad7-67a19e4ac1f9" />


From Oracle

<img width="388" height="67" alt="image" src="https://github.com/user-attachments/assets/f34acc2b-1113-41bf-a17d-10ee91222ba6" />
<img width="801" height="600" alt="image" src="https://github.com/user-attachments/assets/7af3e88e-55ff-4cda-81ed-475eeeb642b9" />
<img width="787" height="605" alt="image" src="https://github.com/user-attachments/assets/a99f6285-4ecb-4e22-b763-97c567f8dfb6" />
<img width="795" height="601" alt="image" src="https://github.com/user-attachments/assets/38b64861-3eae-4ab0-b374-ed94826a0a40" />
<img width="792" height="602" alt="image" src="https://github.com/user-attachments/assets/da676702-30f7-4da1-9f02-bcc1aee07801" />
<img width="793" height="602" alt="image" src="https://github.com/user-attachments/assets/4c253180-6451-4e81-9896-4d93c81ab072" />
<img width="797" height="607" alt="image" src="https://github.com/user-attachments/assets/e0706920-df7c-4520-873d-0be9453afef8" />
<img width="795" height="602" alt="image" src="https://github.com/user-attachments/assets/ab3d5946-c4af-46d2-9317-5720a5f550c8" />
<img width="793" height="603" alt="image" src="https://github.com/user-attachments/assets/61d064b4-9105-4529-93d6-314d09e3059c" />
<img width="793" height="593" alt="image" src="https://github.com/user-attachments/assets/b6c71bc1-3804-471b-9661-897f30765fb4" />
<img width="795" height="602" alt="image" src="https://github.com/user-attachments/assets/fdc4e167-17bb-4780-84bf-9ecd86dc946b" />
<img width="790" height="602" alt="image" src="https://github.com/user-attachments/assets/eb6483cf-b802-4e4f-9fa3-dc9a7c3e4908" />
<img width="787" height="598" alt="image" src="https://github.com/user-attachments/assets/2d2963c3-41c5-4f16-9627-0b22c91e6e97" />
<img width="795" height="600" alt="image" src="https://github.com/user-attachments/assets/8cabe60f-1545-4338-874b-199f1546faf7" />
<img width="796" height="602" alt="image" src="https://github.com/user-attachments/assets/51a5bf2a-87ab-446b-a36f-1fc112f4aad7" />
<img width="815" height="746" alt="image" src="https://github.com/user-attachments/assets/06113adb-4f09-4e90-bf29-e086c0a569bf" />
<img width="1006" height="477" alt="image" src="https://github.com/user-attachments/assets/4ac5e01c-e7c2-4b27-bbee-35d1a562f6c4" />













