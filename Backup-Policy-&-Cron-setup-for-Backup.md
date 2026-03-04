RMAN Retention Policies are two type:

1.Recovery Window :- Keeps backups required to recover database for a specific number of days.

``CONFIGURE RETENTION POLICY TO RECOVERY WINDOW OF 7 DAYS;``

2.Redundancy:- Keeps specific number of full backups.

``CONFIGURE RETENTION POLICY TO REDUNDANCY 2;``

Crontab automatically runs your RMAN backup script at scheduled times without manual intervention.

Create directory where these going to be store
<img width="435" height="20" alt="image" src="https://github.com/user-attachments/assets/1cfe45c7-b1f0-4601-ac16-f61a450277b8" />

create rman script to take full backup through crontab
<img width="461" height="16" alt="image" src="https://github.com/user-attachments/assets/557091b5-7f10-4fc0-aef0-777b4c5d123e" />

Change permission
<img width="1032" height="737" alt="image" src="https://github.com/user-attachments/assets/90129564-7530-444d-8feb-5a69de1b0c1b" />

Schedule rman backup through crontab
<img width="510" height="22" alt="image" src="https://github.com/user-attachments/assets/1c25ab17-4155-4404-82ba-70d39a383096" />
<img width="311" height="20" alt="image" src="https://github.com/user-attachments/assets/6bf4ca4b-3de1-452b-88b7-80c1f93ff1bd" />
<img width="366" height="38" alt="image" src="https://github.com/user-attachments/assets/f63e0a2f-b58e-4253-94a5-f9ada79539a5" />

<img width="685" height="323" alt="image" src="https://github.com/user-attachments/assets/f7328bfd-6075-423d-8682-c5634fe69985" />


