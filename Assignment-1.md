
How to set recovery file destination to '/u01/app/oracle/FRA'
`alter system set db_recovery_file_dest_size = 8900 scope=both;`
<img width="731" height="73" alt="image" src="https://github.com/user-attachments/assets/74deb41d-b571-4818-923e-e5d541823ce1" />

How to set recovery file destination Size to 8900MB.
`SQL> alter system set db_recovery_file_dest_size = 8900 scope=both;`
<img width="612" height="68" alt="image" src="https://github.com/user-attachments/assets/be0f41b8-a040-4c25-8ead-115addf8ddad" />

Before
<img width="732" height="132" alt="image" src="https://github.com/user-attachments/assets/3b88d67a-02cc-43de-824a-50ffa890a37e" />
After
<img width="730" height="186" alt="image" src="https://github.com/user-attachments/assets/f0c46233-a69f-4a02-a380-bf21e7e80c2f" />

How to enable archivelog?
`alter database open;`

<img width="523" height="507" alt="image" src="https://github.com/user-attachments/assets/710ae761-a392-430e-a50d-c5ae1fd68e35" />

How to disable archivelog?

`alter database noarchivelog;`
<img width="532" height="505" alt="image" src="https://github.com/user-attachments/assets/903160eb-00c5-4c69-bc00-23bde95b579d" />


How to Check size of archive generation per day ?
`SQL>  SELECT TO_CHAR(first_time, 'YYYY-MM-DD') AS archive_date,SUM(blocks * block_size) as MB FROM v$archived_log GROUP BY TO_CHAR(first_time, 'YYYY-MM-DD') ORDER BY archive_date;`
<img width="1661" height="182" alt="image" src="https://github.com/user-attachments/assets/0d07c206-ccf0-4edd-8ba4-1a935ddcaefe" />



