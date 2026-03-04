## RMAN Retention Policies are two type:

### 1.Recovery Window :- Keeps backups required to recover database for a specific number of days.

``CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;``

### 2.Redundancy:- Keeps specific number of full backups.

``CONFIGURE RETENTION POLICY TO REDUNDANCY 2;``

Crontab automatically runs your RMAN backup script at scheduled times without manual intervention.

### Create directory where these going to be store

<img width="435" height="20" alt="image" src="https://github.com/user-attachments/assets/1cfe45c7-b1f0-4601-ac16-f61a450277b8" />

### create rman script to take full backup through crontab
<img width="455" height="22" alt="image" src="https://github.com/user-attachments/assets/5e246636-00eb-45d8-a3d6-159328a25f2a" />
<img width="838" height="720" alt="image" src="https://github.com/user-attachments/assets/26f7e299-043f-483d-81c9-8635b4a5ff5e" />

