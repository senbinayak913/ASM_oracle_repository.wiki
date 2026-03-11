 Thses scripts can assist in monitoring tablespace usage within the database.

Oracle tablespace utilization report query. It shows current size, max size, used space, free space, and percentage usage for both permanent tablespaces and temporary tablespaces.


``set pages 999``
``set lines 400``
``SELECT df.tablespace_name tablespace_name,``
 ``max(df.autoextensible) auto_ext,``
 ``round(df.maxbytes / (1024 * 1024), 2) max_ts_size,``
 ``round((df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100, 2) max_ts_pct_used,``
 ``round(df.bytes / (1024 * 1024), 2) curr_ts_size,``
 ``round((df.bytes - sum(fs.bytes)) / (1024 * 1024), 2) used_ts_size,``
 ``round((df.bytes-sum(fs.bytes)) * 100 / df.bytes, 2) ts_pct_used,``
 ``round(sum(fs.bytes) / (1024 * 1024), 2) free_ts_size,``
 ``nvl(round(sum(fs.bytes) * 100 / df.bytes), 2) ts_pct_free``
``FROM dba_free_space fs,``
 ``(select tablespace_name,``
 ``sum(bytes) bytes,``
 ``sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,``
 ``max(autoextensible) autoextensible``
 ``from dba_data_files``
 ``group by tablespace_name) df``
``WHERE fs.tablespace_name (+) = df.tablespace_name``
``GROUP BY df.tablespace_name, df.bytes, df.maxbytes``
``UNION ALL``
``SELECT df.tablespace_name tablespace_name,``
 ``max(df.autoextensible) auto_ext,``
 ``round(df.maxbytes / (1024 * 1024), 2) max_ts_size,``
 ``round((df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100, 2) max_ts_pct_used,``
 ``round(df.bytes / (1024 * 1024), 2) curr_ts_size,``
 ``round((df.bytes - sum(fs.bytes)) / (1024 * 1024), 2) used_ts_size,``
 ``round((df.bytes-sum(fs.bytes)) * 100 / df.bytes, 2) ts_pct_used,``
 ``round(sum(fs.bytes) / (1024 * 1024), 2) free_ts_size,``
 ``nvl(round(sum(fs.bytes) * 100 / df.bytes), 2) ts_pct_free``
``FROM (select tablespace_name, bytes_used bytes``
 ``from V$temp_space_header``
 ``group by tablespace_name, bytes_free, bytes_used) fs,``
 ``(select tablespace_name,``
 ``sum(bytes) bytes,``
 ``sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,``
 ``max(autoextensible) autoextensible``
 ``from dba_temp_files``
 ``group by tablespace_name) df``
``WHERE fs.tablespace_name (+) = df.tablespace_name``
``GROUP BY df.tablespace_name, df.bytes, df.maxbytes``
``ORDER BY 4 DESC;``


<img width="1197" height="237" alt="image" src="https://github.com/user-attachments/assets/d53f3983-3450-42ac-92e9-6870e79da2db" />



``set colsep |``
``set linesize 100 pages 100 trimspool on numwidth 14``
``col name format a25``
``col owner format a15``
``col "Used (GB)" format a15``
``col "Free (GB)" format a15``
``col "(Used) %" format a15``
``col "Size (M)" format a15``
``SELECT d.status "Status", d.tablespace_name "Name",``
 ``TO_CHAR(NVL(a.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Size (GB)",``
 ``TO_CHAR(NVL(a.bytes - NVL(f.bytes, 0), 0)/1024/1024 /1024,'99999999.99') "Used (GB)",``
 ``TO_CHAR(NVL(f.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Free (GB)",``
 ``TO_CHAR(NVL((a.bytes - NVL(f.bytes, 0)) / a.bytes * 100, 0), '990.00') "(Used) %"``
 ``FROM sys.dba_tablespaces d,``
 ``(select tablespace_name, sum(bytes) bytes from dba_data_files group by tablespace_name) a,``
 ``(select tablespace_name, sum(bytes) bytes from dba_free_space group by tablespace_name) f WHERE``
 ``d.tablespace_name = a.tablespace_name(+) AND d.tablespace_name = f.tablespace_name(+) AND NOT``
 ``(d.extent_management like 'LOCAL' AND d.contents like 'TEMPORARY')``
``UNION ALL``
``SELECT d.status``
 ``"Status", d.tablespace_name "Name",``
 ``TO_CHAR(NVL(a.bytes / 1024 / 1024 /1024, 0),'99,999,990.90') "Size (GB)",``
 ``TO_CHAR(NVL(t.bytes,0)/1024/1024 /1024,'99999999.99') "Used (GB)",``
 ``TO_CHAR(NVL((a.bytes -NVL(t.bytes, 0)) / 1024 / 1024 /1024, 0),'99,999,990.90') "Free (GB)",``
 ``TO_CHAR(NVL(t.bytes / a.bytes * 100, 0), '990.00') "(Used) %"``
 ``FROM sys.dba_tablespaces d,``
 ``(select tablespace_name, sum(bytes) bytes from dba_temp_files group by tablespace_name) a,``
 ``(select tablespace_name, sum(bytes_cached) bytes from v$temp_extent_pool group by tablespace_name) t``
 ``WHERE d.tablespace_name = a.tablespace_name(+) AND d.tablespace_name = t.tablespace_name(+) AND``
 ``d.extent_management like 'LOCAL' AND d.contents like 'TEMPORARY';``

<img width="1378" height="212" alt="image" src="https://github.com/user-attachments/assets/042d81fd-4f7a-4b96-9dcd-7c856b283174" />


## To detect tablespaces with less than 10% free space and estimate how much space should be added to bring the free space back to a safe level

``Select a.tablespace_name,sum(a.tots/1048576) Tot_Size, sum(a.sumb/1024) Tot_Free, sum(a.sumb)*100/sum(a.tots) Pct_Free, ceil((((sum(a.tots) * 15) - (sum(a.sumb)*100))/85 )/1048576) Min_Add``
``from (select tablespace_name,0 tots,sum(bytes) sumb``
``from dba_free_space a``
``group by tablespace_name``
``union``
``Select tablespace_name,sum(bytes) tots,0 from dba_data_files``
``group by tablespace_name) a group by a.tablespace_name``
``having sum(a.sumb)*100/sum(a.tots) < 10``
``order by pct_free;``

<img width="1772" height="286" alt="image" src="https://github.com/user-attachments/assets/326f3f10-f766-43f2-ac99-1fb6fea7c153" />

## Oracle tablespace monitoring script to report tablespace capacity, usage, number of files, and autoextend status

``set feedback off``
``set pagesize 70;``
``set linesize 2000``
``set head on``
``COLUMN Tablespace format a25 heading 'Tablespace Name'``
``COLUMN autoextensible format a11 heading 'AutoExtend'``
``COLUMN files_in_tablespace format 999 heading 'Files'``
``COLUMN total_tablespace_space format 99999999 heading 'TotalSpace'``
``COLUMN total_used_space format 99999999 heading 'UsedSpace'``
``COLUMN total_tablespace_free_space format 99999999 heading 'FreeSpace'``
``COLUMN total_used_pct format 9999 heading '%Used'``
``COLUMN total_free_pct format 9999 heading '%Free'``
``COLUMN max_size_of_tablespace format 99999999 heading 'ExtendUpto'``
``COLUM total_auto_used_pct format 999.99 heading 'Max%Used'``
``COLUMN total_auto_free_pct format 999.99 heading 'Max%Free'``
``WITH tbs_auto AS``
``(SELECT DISTINCT tablespace_name, autoextensible``
``FROM dba_data_files``
``WHERE autoextensible = 'YES'),``
``files AS``
``(SELECT tablespace_name, COUNT (*) tbs_files,``
``SUM (BYTES/1024/1024) total_tbs_bytes``
``FROM dba_data_files``
``GROUP BY tablespace_name),``
``fragments AS``
``(SELECT tablespace_name, COUNT (*) tbs_fragments,``
``SUM (BYTES)/1024/1024 total_tbs_free_bytes,``
``MAX (BYTES)/1024/1024 max_free_chunk_bytes``
``FROM dba_free_space``
``GROUP BY tablespace_name),``
``AUTOEXTEND AS``
``(SELECT tablespace_name, SUM (size_to_grow) total_growth_tbs``
``FROM (SELECT tablespace_name, SUM (maxbytes)/1024/1024 size_to_grow``
``FROM dba_data_files``
``WHERE autoextensible = 'YES'``
``GROUP BY tablespace_name``
``UNION``
``SELECT tablespace_name, SUM (BYTES)/1024/1024 size_to_grow``
``FROM dba_data_files``
``WHERE autoextensible = 'NO'``
``GROUP BY tablespace_name)``
``GROUP BY tablespace_name)``
``SELECT c.instance_name,a.tablespace_name Tablespace,``
``CASE tbs_auto.autoextensible``
``WHEN 'YES'``
``THEN 'YES'``
``ELSE 'NO'``
``END AS autoextensible,``
``files.tbs_files files_in_tablespace,``
``files.total_tbs_bytes total_tablespace_space,``
``(files.total_tbs_bytes - fragments.total_tbs_free_bytes``
``) total_used_space,``
``fragments.total_tbs_free_bytes total_tablespace_free_space,``
``round(( ( (files.total_tbs_bytes - fragments.total_tbs_free_bytes)``
``/ files.total_tbs_bytes``
``)``
``* 100``
``)) total_used_pct,``
``round(((fragments.total_tbs_free_bytes / files.total_tbs_bytes) * 100``
``)) total_free_pct``
``FROM dba_tablespaces a,v$instance c , files, fragments, AUTOEXTEND, tbs_auto``
``WHERE a.tablespace_name = files.tablespace_name``
``AND a.tablespace_name = fragments.tablespace_name``
``AND a.tablespace_name = AUTOEXTEND.tablespace_name``
``AND a.tablespace_name = tbs_auto.tablespace_name(+)``
``order by total_free_pct;``

<img width="1130" height="246" alt="image" src="https://github.com/user-attachments/assets/8423b270-0cd7-4d84-9249-8320cf90948d" />

## Check Tablespace Utilization in Multitenant Database

``SET LINESIZE 132 PAGESIZE 100``
``COLUMN con_name FORMAT A15 HEADING "Container|Name"``
``COLUMN tablespace_name FORMAT A15``
``COLUMN fsm FORMAT 999,999,999,999 HEADING "Free|Space (MB)"``
``COLUMN apm FORMAT 999,999,999,999 HEADING "Allocated|Space (MB)"``
 
``-- Compute and Break for Summaries``
``COMPUTE SUM OF fsm apm ON REPORT``
``BREAK ON REPORT ON con_id ON con_name ON tablespace_name``
 
``-- Query to Get Tablespace Utilization``
``WITH x AS (``
    ``SELECT``
        ``c1.con_id,``
        ``cf1.tablespace_name,``
        ``SUM(cf1.bytes) / 1024 / 1024 AS fsm``
    ``FROM``
        ``cdb_free_space cf1,``
        ``v$containers c1``
    ``WHERE``
        ``cf1.con_id = c1.con_id``
    ``GROUP BY``
        ``c1.con_id,``
        ``cf1.tablespace_name``
``),``
``y AS (``
    ``SELECT``
        ``c2.con_id,``
        ``cd.tablespace_name,``
        ``SUM(cd.bytes) / 1024 / 1024 AS apm``
    ``FROM``
        ``cdb_data_files cd,``
        ``v$containers c2``
    ``WHERE``
        ``cd.con_id = c2.con_id``
    ``GROUP BY``
        ``c2.con_id,``
        ``cd.tablespace_name``
``)``
``SELECT``
    ``x.con_id,``
    ``v.name AS con_name,``
    ``x.tablespace_name,``
    ``x.fsm,``
    ``y.apm``
``FROM``
    ``x,``
    ``y,``
    ``v$containers v``
``WHERE``
    ``x.con_id = y.con_id``
    ``AND x.tablespace_name = y.tablespace_name``
    ``AND v.con_id = y.con_id``
``UNION``
``SELECT``
    ``vc2.con_id,``
    ``vc2.name,``
    ``tf.tablespace_name,``
    ``NULL AS fsm,``
    ``SUM(tf.bytes) / 1024 / 1024 AS apm``
``FROM``
    ``v$containers vc2,``
    ``cdb_temp_files tf``
``WHERE``
    ``vc2.con_id = tf.con_id``
``GROUP BY``
    ``vc2.con_id,``
    ``vc2.name,``
    ``tf.tablespace_name``
``ORDER BY``
    ``1, 2;``

<img width="1065" height="223" alt="image" src="https://github.com/user-attachments/assets/998adddb-6eef-4d87-9ad6-a69a25ec88ba" />



