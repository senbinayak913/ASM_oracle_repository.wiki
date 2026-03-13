How to genarate ASH report go to the location /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin

Login to the database

Run the ASH report script
<img width="606" height="132" alt="image" src="https://github.com/user-attachments/assets/f07a59d8-ed18-410e-8088-23b0d181df7a" />

Choose the report format
<img width="552" height="146" alt="image" src="https://github.com/user-attachments/assets/0e058bae-7659-4f35-a6c8-260735505c39" />

Specify the time frame
<img width="590" height="521" alt="image" src="https://github.com/user-attachments/assets/6e988bb2-31c6-409c-8974-e55389e6fc67" />

Enter report file name
<img width="778" height="150" alt="image" src="https://github.com/user-attachments/assets/d4dfb029-f2bc-4475-8b34-c88009b85216" />

Report

<html>
<body>
<!--StartFragment--><h1 class="awr" style="font: bold 20pt Arial, Helvetica, Geneva, sans-serif; color: rgb(51, 102, 153); background-color: rgb(255, 255, 255); border-bottom: 1px solid rgb(204, 204, 153); margin-top: 0pt; margin-bottom: 0pt; padding: 0px; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">ASH Report For PROD/prod</h1><p style="color: rgb(0, 0, 0); font-family: Arial, Helvetica, Geneva, sans-serif; font-size: 13.3333px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 700; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
DB Name | DB Id | Instance | Inst num | Release | RAC | Host
-- | -- | -- | -- | -- | -- | --
PROD | 626857547 | prod | 1 | 19.0.0.0.0 | NO | localhost.localdomain

<p style="color: rgb(0, 0, 0); font-family: Arial, Helvetica, Geneva, sans-serif; font-size: 13.3333px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 700; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><br><a class="awr" href="#top" style="font: bold 8pt Arial, Helvetica, sans-serif; color: rgb(102, 51, 0); vertical-align: top; margin-top: 0pt; margin-bottom: 0pt;">Back to Top</a></p><p style="color: rgb(0, 0, 0); font-family: Arial, Helvetica, Geneva, sans-serif; font-size: 13.3333px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 700; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"></p><p style="color: rgb(0, 0, 0); font-family: Arial, Helvetica, Geneva, sans-serif; font-size: 13.3333px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 700; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">End of Report</p><!--EndFragment-->
</body>
</html>ASH Report For PROD/prod
DB Name	DB Id	Instance	Inst num	Release	RAC	Host
PROD	626857547	prod	1	19.0.0.0.0	NO	localhost.localdomain


CPUs	SGA Size	Buffer Cache	Shared Pool	ASH Buffer Size	In-memory Area Size
1	1,424M (100%)	320M (22.5%)	259M (18.2%)	Not Available	0.0M (0.0%)


Sample Time	Data Source
Analysis Begin Time:	13-Mar-26 11:30:00	DBA_HIST_ACTIVE_SESS_HISTORY
in AWR snapshot 65
Analysis End Time:	14-Mar-26 01:11:04	DBA_HIST_ACTIVE_SESS_HISTORY
in AWR snapshot 67
+ V$ACTIVE_SESSION_HISTORY
Elapsed Time:	821.1 (mins)	Missing 601.0 mins (73%) of activity
Sample Count:	77	 
Average Active Sessions:	0.02	 
Avg. Active Session per CPU:	0.02	 
Report Target:	None specified	 


ASH Report
[Top Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#101)
[Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Top PL/SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10380)
[Top Java](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10390)
[Top Call Types](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10391)
[Top Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#105)
[Top Objects/Files/Latches](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#106)
[Activity Over Time](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10200)

[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top Events
[Top User Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10010)
[Top Background Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10020)
[Top Event P1/P2/P3 Values](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10030)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top User Events
Event	Event Class	% Event	Avg Active Sessions
CPU + Wait for CPU	CPU	1.30	0.00
[Back to Top Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#101)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Background Events
Event	Event Class	% Activity	Avg Active Sessions
CPU + Wait for CPU	CPU	81.82	0.01
db file sequential read	User I/O	3.90	0.00
db file async I/O submit	System I/O	2.60	0.00
flashback log file write	System I/O	2.60	0.00
enq: PR - contention	Other	1.30	0.00
[Back to Top Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#101)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Event P1/P2/P3 Values
Event	% Event	P1 Value, P2 Value, P3 Value	% Activity	Parameter 1	Parameter 2	Parameter 3
db file sequential read	3.90	"1","109594","1"	1.30	file#	block#	blocks
db file sequential read	3.8961038961038961038961038961038961039	"3","63868","2"	1.30	file#	block#	blocks
db file sequential read	3.8961038961038961038961038961038961039	"3","66678","1"	1.30	file#	block#	blocks
db file async I/O submit	2.60	"1","0","0"	2.60	requests	interrupt	timeout
flashback log file write	2.60	"3","7272","1048576"	1.30	log#	block#	Bytes
flashback log file write	2.5974025974025974025974025974025974026	"3","8823","114688"	1.30	log#	block#	Bytes
enq: PR - contention	1.30	"1347551238","0","0"	1.30	name|mode	type	dtp
log file parallel write	1.30	"1","14","1"	1.30	files	blocks	requests
[Back to Top Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#101)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Load Profile
[Top Containers](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10392)
[Top Service/Module](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10100)
[Top Client IDs](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10110)
[Top SQL Command Types](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10120)
[Top Phases of Execution](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10130)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top Containers
Container Name	Count	% Activity	Avg Active Sessions
prod	77	100.00	0.02
[Back to Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Service/Module
Service	Module	% Activity	Action	% Action
SYS$BACKGROUND	UNNAMED	80.52	UNNAMED	80.52
SYS$BACKGROUND	MMON_SLAVE	9.09	Automatic Report Flush	2.60
SYS$BACKGROUND	MMON_SLAVE	9.09090909090909090909090909090909090909	Monitor FRA Space	2.60
SYS$BACKGROUND	MMON_SLAVE	9.09090909090909090909090909090909090909	Auto-Flush Slave Action	1.30
SYS$USERS	DBMS_SCHEDULER	9.09	ORA$AT_OS_OPT_SY_364	5.19
SYS$USERS	DBMS_SCHEDULER	9.09090909090909090909090909090909090909	ORA$AT_SQ_SQL_SW_366	2.60
SYS$USERS	DBMS_SCHEDULER	9.09090909090909090909090909090909090909	CLEANUP_TRANSIENT_PKG	1.30
SYS$USERS	sqlplus@localhost.localdomain (TNS V1-V3)	1.30	UNNAMED	1.30
[Back to Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Client IDs
No data exists for this section of the report.

[Back to Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top SQL Command Types
'Distinct SQLIDs' is the count of the distinct number of SQLIDs with the given SQL Command Type found over all the ASH samples in the analysis period
SQL Command Type	Distinct SQLIDs	% Activity	Avg Active Sessions
SELECT	10	14.29	0.00
INSERT	2	2.60	0.00
DELETE	1	1.30	0.00
PL/SQL EXECUTE	1	1.30	0.00
CALL METHOD	1	1.30	0.00
[Back to Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Phases of Execution
Phase of Execution	% Activity	Avg Active Sessions
Hard Parse	1.30	0.00
Parse	1.30	0.00
SQL Execution	1.30	0.00
[Back to Load Profile](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#102)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top SQL
[Top SQL with Top Events](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10300)
[Top SQL with Top Row Sources](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10305)
[Top SQL using literals](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10370)
[Top Parsing Module/Action](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10375)
[Complete List of SQL Text](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#99997)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top SQL with Top Events
SQL ID	FullPlanhash	Planhash	Sampled # of Executions	% Activity	Event	% Event	Top Row Source	% RwSrc	SQL Text	Container Name
[22356bkgsdcnh](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#22356bkgsdcnh)	1024884034	585200625	2	2.60	CPU + Wait for CPU	1.30	FIXED TABLE - FIXED INDEX	1.30	SELECT COUNT(*) FROM X$KSPPI A...	prod
22356bkgsdcnh	1024884034	585200625	2	2.5974025974025974025974025974025974026	resmgr:cpu quantum	1.30	FIXED TABLE - FULL	1.30		prod
[3mkdy3ns38nxf](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3mkdy3ns38nxf)	3637707833	1225400184	1	1.30	db file sequential read	1.30	DELETE	1.30	** SQL Text Not Available **	prod
[3vc634zd63yf0](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3vc634zd63yf0)	 	 	0	1.30	CPU + Wait for CPU	1.30	** Row Source Not Available **	1.30	DECLARE job BINARY_INTEGER := ...	prod
[3wrrjm9qtr2my](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3wrrjm9qtr2my)	 	 	0	1.30	row cache mutex	1.30	** Row Source Not Available **	1.30	SELECT T.CLIENT_ID, T.OPERATIO...	prod
[4u68w2ms5tnav](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#4u68w2ms5tnav)	2657291589	3139749433	1	1.30	db file sequential read	1.30	** Row Source Not Available **	1.30	insert into wri$_adv_sqlt_plan...	prod
[Back to Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top SQL with Top Row Sources
SQL ID	FullPlanHash	PlanHash	Sampled # of Executions	% Activity	Row Source	% RwSrc	Top Event	% Event	SQL Text	Container Name
[22356bkgsdcnh](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#22356bkgsdcnh)	1024884034	585200625	2	2.60	FIXED TABLE - FULL	1.30	resmgr:cpu quantum	1.30	SELECT COUNT(*) FROM X$KSPPI A...	prod
22356bkgsdcnh	1024884034	585200625	2	2.5974025974025974025974025974025974026	FIXED TABLE - FIXED INDEX	1.30	CPU + Wait for CPU	1.30		prod
[3mkdy3ns38nxf](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3mkdy3ns38nxf)	3637707833	1225400184	1	1.30	DELETE	1.30	db file sequential read	1.30	** SQL Text Not Available **	prod
[3vc634zd63yf0](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3vc634zd63yf0)	 	 	0	1.30	** Row Source Not Available **	1.30	CPU + Wait for CPU	1.30	DECLARE job BINARY_INTEGER := ...	prod
[3wrrjm9qtr2my](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#3wrrjm9qtr2my)	 	 	0	1.30	** Row Source Not Available **	1.30	row cache mutex	1.30	SELECT T.CLIENT_ID, T.OPERATIO...	prod
[4u68w2ms5tnav](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#4u68w2ms5tnav)	2657291589	3139749433	1	1.30	** Row Source Not Available **	1.30	db file sequential read	1.30	insert into wri$_adv_sqlt_plan...	prod
[Back to Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top SQL using literals
No data exists for this section of the report.

[Back to Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Parsing Module/Action
Module	Action	% Activity	Event	% Event
sqlplus@localhost.localdomain (TNS V1-V3)	 	1.30	CPU + Wait for CPU	1.30
[Back to Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Complete List of SQL Text
SQL Id	SQL Text
22356bkgsdcnh	SELECT COUNT(*) FROM X$KSPPI A,  X$KSPPCV2 B WHERE A.INDX + 1 = KSPFTCTXPN AND KSPPINM = '_deferred_log_dest_is_valid' AND UPPER(KSPFTCTXVL)='TRUE'
3mkdy3ns38nxf	** SQL Text Not Available **
3vc634zd63yf0	DECLARE job BINARY_INTEGER := :job;  next_date TIMESTAMP WITH TIME ZONE := :mydate;  broken BOOLEAN := FALSE;  job_name VARCHAR2(128) := :job_name;  job_subname VARCHAR2(128) := :job_subname;  job_owner VARCHAR2(128) := :job_owner;  job_start TIMESTAMP WITH TIME ZONE := :job_start;  job_scheduled_start TIMESTAMP WITH TIME ZONE := :job_scheduled_start;  window_start TIMESTAMP WITH TIME ZONE := :window_start;  window_end TIMESTAMP WITH TIME ZONE := :window_end;  chain_id VARCHAR2(14) :=  :chainid;  credential_owner VARCHAR2(128) := :credown;  credential_name  VARCHAR2(128) := :crednam;  destination_owner VARCHAR2(128) := :destown;  destination_name VARCHAR2(128) := :destnam;  job_dest_id varchar2(14) := :jdestid;  log_id number := :log_id;  BEGIN  declare
                  myinterval number;
                begin
                  myinterval := dbms_pdb.cle
anup_task(5);
                  if myinterval <> 0 then
                    next_date := systimestamp +
                      numtodsinterval(myinterval,  'second');
                  end if;
                end;  :mydate := next_date; IF broken THEN :b := 1; ELSE :b := 0; END IF; END; 
3wrrjm9qtr2my	SELECT T.CLIENT_ID,          T.OPERATION_ID,          T.TARGET_TYPE,          T.TARGET_NAME,          T.CURR_JOB_NAME,          TO_NUMBER(BITAND(T.ATTRIBUTES,  131072)),          CASE NVL((SELECT J.STATE                     FROM DBA_SCHEDULER_JOBS J                    WHERE T.CURR_JOB_NAME = J.JOB_NAME),  'MISSING')           WHEN 'MISSING' THEN 4           WHEN 'RUNNING' THEN 1           WHEN 'DISABLED' THEN 2           WHEN 'SCHEDULED' THEN 3           WHEN 'RETRY SCHEDULED' THEN 99           WHEN 'COMPLETED' THEN 99           WHEN 'BROKEN' THEN 99           WHEN 'FAILED' THEN 99           WHEN 'REMOTE' THEN 99           WHEN 'SUCCEEDED' THEN 99           WHEN 'STOPPED' THEN 99           WHEN 'CHAIN_STALLED' THEN 99           ELSE 99         END AS CONSOLIDATED_STATE,          CASE NVL(JRD.STATUS, 'MISSING')           WHEN 'MISSING' THEN 4           W
HEN 'SUCCEEDED' THEN 10           WHEN 'FAILED' THEN 11           WHEN 'STOPPED' THEN             CASE             WHEN JRD.ADDITIONAL_INFO LIKE '%called by user%' THEN 12             WHEN JRD.ADDITIONAL_INFO LIKE '%window was closed%' THEN 13             WHEN JRD.ADDITIONAL_INFO LIKE 'ORA-01014%' THEN 14               ELSE 15             END           ELSE 99         END AS STATUS,          NVL(JRD.RUN_DURATION,  INTERVAL '0' SECOND),          NVL(JRD.CPU_USED,  INTERVAL '0' SECOND),          NVL(JRD.ERROR#,  0),          NVL(JRD.STATUS, 'NO LOG ENTRY') || '(jrd)' AS DBG_STATUS,          NVL((SELECT J.STATE                FROM DBA_SCHEDULER_JOBS J               WHERE T.CURR_JOB_NAME = J.JOB_NAME), 'MISSING') ||'(jobs)'         AS DBG_STATE,          NVL(JRD.LOG_DATE, TIMESTAMP '2001-01-01 01:01:01.01 +01:01'),          NVL(JRD.LOG_ID,  0)    FROM KET$_CLIENT_TASKS T,  DBA_SCHEDULER_JOB_RUN_DETAILS JRD   WHERE T.CURR_JOB_NAME IS NOT NULL     AND T.CURR_JOB_NAME = JRD.JOB_NAME(+)     AN
D 'SYS' = JRD.OWNER(+)
4u68w2ms5tnav	insert into wri$_adv_sqlt_plans(statement_id,  timestamp,  operation,  options, object_node,  object_owner,  object_name,  object_instance,  object_type, search_columns,  id,  parent_id,  position,  other, optimizer,  cost,  cardinality,  bytes,  other_tag, partition_start,  partition_stop,  partition_id, distribution,  cpu_cost,  io_cost,  temp_space,  access_predicates, filter_predicates,  projection,  time,  qblock_name,  object_alias, plan_id,  depth,  remarks,  other_xml,  outrows,  starts) values(:1, :2, :3, :4, :5, :6, :7, :8, :9, :10, :11, :12, :13, :14, :15, :16, :17, :18, :19, :20, :21, :22, :23, :24, :25, :26, :27, :28, :29, :30, :31, :32, :33, :34, :35, :36, :37, :38)

[Back to Top SQL](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#104)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top PL/SQL Procedures
'PL/SQL entry subprogram' represents the application's top-level entry-point(procedure, function, trigger, package initialization or RPC call) into PL/SQL.
'PL/SQL current subprogram' is the pl/sql subprogram being executed at the point of sampling . If the value is 'SQL', it represents the percentage of time spent executing SQL for the particular plsql entry subprogram
PLSQL Entry Subprogram	% Activity	PLSQL Current Subprogram	% Current	Container Name
SYS.DBMS_STATS.GATHER_DATABASE_STATS_JOB_PROC	5.19	SQL	5.19	prod
SYS.DBMS_SPM.EXECUTE_EVOLVE_TASK	2.60	SQL	2.60	prod
SYS.DBMS_AUTO_REPORT_INTERNAL.I_SAVE_REPORT	1.30	SQL	1.30	prod
SYS.DBMS_WORKLOAD_REPOSITORY.ASH_REPORT_HTML	1.30	SQL	1.30	prod
SYS.DBMS_QOPATCH.GET_OPATCH_LSINVENTORY	1.30	SQL	1.30	prod

[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top Java Workload
No data exists for this section of the report.


[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top Call Types
Call Type	Count	% Activity	Avg Active Sessions
LOB/FILE operations	8	10.39	0.00

[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top Sessions
[Top Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10310)
[Top Blocking Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10320)
[Top Sessions running PQs](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10330)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top Sessions
'# Samples Active' shows the number of ASH samples in which the session was found waiting for that particular event. The percentage shown in this column is calculated with respect to wall clock time and not total database activity.
'XIDs' shows the number of distinct transaction IDs sampled in ASH when the session was waiting for that particular event
For sessions running Parallel Queries, this section will NOT aggregate the PQ slave activity into the session issuing the PQ. Refer to the 'Top Sessions running PQs' section for such statistics.
Sid, Serial#	% Activity	Event	% Event	User	Program	# Samples Active	XIDs
4,63866	45.45	CPU + Wait for CPU	45.45	SYS	oracle@localho...domain (PSP0)	35/4,926 [ 1%]	0
4,54507	20.78	CPU + Wait for CPU	20.78	SYS	oracle@localho...domain (PSP0)	16/4,926 [ 0%]	0
66,42886	5.19	CPU + Wait for CPU	3.90	SYS	oracle@localho...domain (J000)	3/4,926 [ 0%]	0
66,42886	5.19480519480519480519480519480519480519	db file sequential read	1.30	SYS	oracle@localho...domain (J000)	1/4,926 [ 0%]	1
30,15437	3.90	CPU + Wait for CPU	1.30	SYS	oracle@localho...domain (MMON)	1/4,926 [ 0%]	0
30,15437	3.8961038961038961038961038961038961039	log file sync	1.30	SYS	oracle@localho...domain (MMON)	1/4,926 [ 0%]	0
30,15437	3.8961038961038961038961038961038961039	oracle thread bootstrap	1.30	SYS	oracle@localho...domain (MMON)	1/4,926 [ 0%]	0
38,12817	2.60	flashback log file write	2.60	SYS	oracle@localho...domain (RVWR)	2/4,926 [ 0%]	0
[Back to Top Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#105)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Blocking Sessions
Blocking session activity percentages are calculated with respect to waits on enqueues, latches and "buffer busy" only
'% Activity' represents the load on the database caused by a particular blocking session
'# Samples Active' shows the number of ASH samples in which the blocking session was found active.
'XIDs' shows the number of distinct transaction IDs sampled in ASH when the blocking session was found active.
Blocking Sid (Inst)	% Activity	Event Caused	% Event	User	Program	# Samples Active	XIDs
19,50536( 1)	1.30	log file sync	1.30	SYS	oracle@localho...domain (LGWR)	1/4,926 [ 0%]	0
30,15437( 1)	1.30	enq: PR - contention	1.30	SYS	oracle@localho...domain (MMON)	3/4,926 [ 0%]	0
[Back to Top Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#105)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Sessions running PQs
No data exists for this section of the report.

[Back to Top Sessions](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#105)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Top Objects/Files/Latches
[Top DB Objects](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10340)
[Top DB Files](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10350)
[Top Latches](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#10360)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)

Top DB Objects
With respect to Application, Cluster, User I/O, buffer busy waits and In-Memory DB events only.
Tablespace name is not available for reports generated from the root PDB of a consolidated database.
When ** MISSING ** occurs, some of the object attributes may not be available.
Object ID	% Activity	Event	% Event	Object Name (Type)	Tablespace	Container Name
74545	1.30	db file sequential read	1.30	SYS.WRH$_SYSSTAT.WRH$_SYSSTAT_626857547_49 (TABLE PARTITION)	SYSAUX	prod
[Back to Top Objects/Files/Latches](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#106)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top DB Files
With respect to Cluster and User I/O events only.
File ID	% Activity	Event	% Event	File Name	Tablespace
3	1.30	db file sequential read	1.30	/u01/app/oracle/oradata/PROD/sysaux01.dbf	SYSAUX
[Back to Top Objects/Files/Latches](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#106)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


Top Latches
No data exists for this section of the report.

[Back to Top Objects/Files/Latches](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#106)
[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)



Activity Over Time
Analysis period is divided into smaller time slots
Top 3 events are reported in each of those slots
'Slot Count' shows the number of ASH samples in that slot
'Event Count' shows the number of ASH samples waiting for that event in that slot
'% Event' is 'Event Count' over all ASH samples in the analysis period
Slot Time (Duration)	Slot Count	Event	Event Count	% Event
11:30:00 (30.0 min)	16	CPU + Wait for CPU	15	19.48
11:30:00 (30.0 min)	16	db file async I/O submit	1	1.30
12:00:00 (80.0 min)	22	CPU + Wait for CPU	22	28.57
21:20:00 (80.0 min)	12	CPU + Wait for CPU	7	9.09
21:20:00 (80.0 min)	12	db file sequential read	3	3.90
21:20:00 (80.0 min)	12	log file parallel write	1	1.30
22:40:00 (80.0 min)	10	CPU + Wait for CPU	8	10.39
22:40:00 (80.0 min)	10	flashback log file write	1	1.30
22:40:00 (80.0 min)	10	log file sync	1	1.30
00:00:00 (71.1 min)	17	CPU + Wait for CPU	12	15.58
00:00:00 (71.1 min)	17	db file async I/O submit	1	1.30
00:00:00 (71.1 min)	17	enq: PR - contention	1	1.30

[Back to Top](https://github.com/senbinayak913/ASM_oracle_repository/wiki/Report-Generation%28ASH%29/_edit#top)


End of Report
