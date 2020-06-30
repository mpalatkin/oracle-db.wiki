-- sqlplus output
set wrap off line 200 pagesize 4000

-- Find session
select ss.sid from v$session ss, v$process pp where ss.paddr=pp.addr and pp.spid='30692';
select pp.spid from v$session ss, v$process pp where ss.paddr=pp.addr and ss.sid='482';

-- Text and binds
select * from DBA_HIST_SQLTEXT where sql_id='bnya2tc94pk8u';
select * from dba_hist_sqlbind where sql_id='1cst6ytdkqh3c' order by last_captured desc nulls last;
select * from V$SQL_BIND_CAPTURE where sql_id='33gz0nab8xv39' order by last_captured desc;

--locked objects
select * from V$LOCKED_OBJECT vl, dba_objects do where vl.object_id=do.object_id  and lower(do.object_name)=

-- DDL History
select * from sys.DDL_WATCH_LOG

--change user in current session
ALTER SESSION SET CURRENT_SCHEMA=DWHREAD

-- indexes work begin
SELECT p.object_name c1,
p.operation c2,
p.options c3,
COUNT(1) c4
FROM dba_hist_sql_plan p,
dba_hist_sqlstat s
WHERE p.object_owner <> 'SYS'
AND p.operation LIKE '%INDEX%'
AND p.sql_id = s.sql_id
GROUP BY p.object_name,
p.operation,
p.options
ORDER BY 1,2,3;


select * from dba_indexes where index_name='IDX_CUSTOMER_ADDRESS_ADDRID';
-- indexes work end

-- PARTITIONS
select * from DBA_TAB_PARTITIONS where TABLE_OWNER='TARGET' and TABLE_NAME='CR_ACCOUNT_F';
SELECT * FROM DBA_IND_PARTITIONS where STATUS <> 'USABLE' and INDEX_NAME like ('CR_ACCOUNT_F_INX20'); and PARTITION_NAME='D20130103';
select * from DBA_IND_PARTITIONS where INDEX_NAME='CR_ACCOUNT_F_INX20'; and partition_name='D20130201';
select * from dba_ind_columns where INDEX_NAME='GL_PAYDOC_F_INX9';


select * from DBA_SQL_PROFILES order by created desc;


alter index TARGET.CR_ACCOUNT_F_INX34 MODIFY PARTITION D20140408 UNUSABLE;
alter index TARGET.CR_ACCOUNT_F_INX20 REBUILD PARTITION D20140401;

-- Tweak sql monitor
alter system set "_sqlmon_max_planlines"=500;

-- gather table stats
begin
dbms_stats.gather_table_stats(
ownname => 'ETL', 
tabname => 'STG_WKT_TMP_FCT_SERVICE_SUBS',
cascade => true,
method_opt => 'FOR ALL COLUMNS SIZE AUTO',
degree => 4);
end;

-- gather table stats by partition
begin
dbms_stats.gather_table_stats(
ownname => 'DWH', 
tabname => 'FCT_PREP_RECHARGES_N',
partname => 'P20150731',
granularity => 'partition',
degree => 4);
end;

-- report user


alter SESSION set skip_unusable_indexes=false;

-- trace
alter session set events '1722 trace name errorstack level 3';
ALTER SESSION SET STATISTICS_LEVEL=ALL;
alter session set TIMED_STATISTICS=true;
ALTER SESSION SET TRACEFILE_IDENTIFIER = "WO0000000292896";
ALTER SESSION SET sql_trace=TRUE;
sql-query
ALTER SESSION SET sql_trace=FALSE;
ALTER SESSION SET STATISTICS_LEVEL=TYPICAL;
tkprof /opt/oracle/admin/SLFC/udump/slfc_ora_19507.trc JOB_TRACE.txt explain=sys waits=yes sort=exeela


select cur.code , cred.currency from (select /*+ full(cr) */ distinct(cr.gl_currency) currency from target.cr_account_f cr ) cred inner join target.gl_currency_d cur on cur.id = cred.currency
select blocking_session, username, osuser, machine, program, module, action, logon_time, wait_time, seconds_in_wait from v$session where blocking_session is not null;


create index DDUTYREST_DBT_INX0 on rsuser.ddutyrest_dbt (t_restdate) nosegment tablespace index_creator;
drop index DDUTYREST_DBT_INX0;
alter session set "_use_nosegment_indexes"=true;
select * from dba_indexes where index_name='DDUTYREST_DBT_INX0';


select blocking_session, username, osuser, machine, program, module, action, logon_time, wait_time, seconds_in_wait from v$session where blocking_session is not null;


SELECT to_number(value) shared_pool_size,
sum_obj_size,
sum_sql_size,
sum_user_size,
(sum_obj_size + sum_sql_size+sum_user_size)* 1.3 min_shared_pool
FROM
(SELECT SUM(sharable_mem) sum_obj_size FROM v$db_object_cache
),
(SELECT SUM(sharable_mem) sum_sql_size FROM v$sqlarea
),
(SELECT SUM(250 * users_opening) sum_user_size FROM v$sqlarea
),
v$parameter
WHERE name = 'shared_pool_size';


SELECT SUM(bytes), 'all' FROM v$sgastat WHERE pool LIKE 'shared%'
UNION
SELECT SUM(bytes),
'free'
FROM v$sgastat
WHERE pool LIKE 'shared%'
AND name LIKE 'free%';


alter system flush shared_pool;


SELECT z.table_name,
z.partition_name,
z.compression,
z.compress_for,
z.tablespace_name,
'alter table '||z.table_name||' move partition '||z.partition_name||' compress for oltp;' t,


' ALTER TABLE '||z.table_name||' MODIFY PARTITION '||z.partition_name||' UNUSABLE LOCAL INDEXES; ',
' ALTER TABLE '||z.table_name||' MODIFY PARTITION '||z.partition_name||' REBUILD UNUSABLE LOCAL INDEXES; '
FROM user_tab_partitions z
where z.table_name = 'DS_ACCOUNT_F';

SELECT SUM(bytes/1024/1024) mb,
'free'
FROM v$sgastat
WHERE pool LIKE 'shared%'
AND name LIKE 'free%';


exec dbms_stats.gather_index_stats('RSUSER','DARHDOC_DBT_IDX3');
create index staging.DSBOKSVOD_DBT_INX0 on RSUSER.DSBOKSVOD_DBT(T_TYPEOPER,T_IAPPLICLINKKIND, T_APPLICLINKKEY);
alter index staging.DSBOKSVOD_DBT_INX0 INVISIBLE;
drop index staging.DSBOKSVOD_DBT_INX0;
alter session set "_use_nosegment_indexes"=true;
drop index staging.DARHDOC_DBT_INX_TST;


--send mail
begin staging.sendemail('pppmick@gmail.com',
'plan stable',
'Enter value for report_type:
Enter value for num_days:
Enter value for begin_snap:
Enter value for end_snap:
Enter value for sql_id:
Enter value for report_name:');end;


--log miner begin
EXEC dbms_logmnr.add_logfile(OPTIONS => dbms_logmnr.addfile, logfilename => '/u02/app/oracle/archivelog_rs/RS_arch_1_683_868997726.log');
EXEC dbms_logmnr.start_logmnr( OPTIONS => dbms_logmnr.dict_from_redo_logs);
select * from v$logmnr_contents where table_name='DREGISTRY_DBT'; 
exec dbms_logmnr.end_logmnr();
select * from v$archived_log@RSBANKV6.EUBANK.KZ where name='CWDBDVLP';
select * from DBA_REGISTERED_ARCHIVED_LOG;
--log miner end


--extended stats
select dbms_stats.report_col_usage('RSUSER','DPCESTIM_DBT') from dual;
select dbms_stats.report_col_usage('TARGET','DS_CONST_CONTRACT_ACC_MAP') from dual;
Select dbms_stats.create_extended_stats('TARGET','DS_CONST_CONTRACT_ACC_MAP') from Dual;
exec dbms_stats.gather_table_stats('TARGET','DS_CONST_CONTRACT_ACC_MAP');


begin
dbms_stats.gather_table_stats('RSUSER','DPCESTIM_DBT',degree=>8);
dbms_stats.gather_table_stats('TARGET','DS_CONST_CONTRACT_ACC_MAP',degree=>8);
end;


SELECT extension_name, extension
FROM dba_stat_extensions
WHERE table_name = 'DS_CONST_CONTRACT_ACC_MAP';


-- ASH report
alter session set NLS_LANGUAGE='AMERICAN';
alter session set NLS_TERRITORY='AMERICA';
alter session set nls_date_format='dd.mm.yyyy HH24:MI:SS';
select * from DBA_HIST_SNAPSHOT order by snap_id desc;
Select *
from table(dbms_workload_repository.ASH_report_html(
l_dbid => 1889706779,
l_inst_num => 1,
l_btime => TO_DATE('03.07.2015 02:00:00', 'dd.mm.yyyy HH24:MI:SS'),
l_etime => TO_DATE('03.07.2015 05:30:00', 'dd.mm.yyyy HH24:MI:SS'),
l_options => 0,
l_slot_width => 0,
l_sid => null,
l_sql_id => null,
l_wait_class => null,
l_service_hash => null,
l_module => null,
l_action => null,
l_client_id => null,
l_plsql_entry => null));


-- AWR_SQL_HISTORY
select * from DBA_HIST_SNAPSHOT order by snap_id desc;
select * from table(dbms_xplan.display_awr(sql_id=>'6mcpb06rctk0x',format=>'+peeked_binds'))

select * from table (dbms_workload_repository.AWR_SQL_REPORT_HTML (
l_dbid => 1102938397,
l_inst_num => 1,
l_bid => 46764, --begin snap from DBA_HIST_SNAPSHOT
l_eid => 48938, --as snap DBA_HIST_SNAPSHOT
l_sqlid => '6mcpb06rctk0x', -- sql_id
l_options => 0));

-- AWR_REPORT
select * from DBA_HIST_SNAPSHOT order by snap_id desc;

select * from table (DBMS_WORKLOAD_REPOSITORY.AWR_REPORT_HTML(
   l_dbid => ,
   l_inst_num => 1,
   l_bid => ,
   l_eid => ));

-- sql monitor
-- longops
-- tablespace usage

-- sql profile
-- Create SQL Tuning Set (STS)
BEGIN
DBMS_SQLTUNE.CREATE_SQLSET(
sqlset_name => 'MySTS469q6xtwn590n',
description => 'SQL Tuning Set for loading plan into SQL Plan Baseline');
END;
/
-- Populate STS from AWR, using a time duration when the desired plan was used
-- List out snapshot times using : SELECT SNAP_ID, BEGIN_INTERVAL_TIME, END_INTERVAL_TIME FROM dba_hist_snapshot ORDER BY END_INTERVAL_TIME DESC;
-- Specify the sql_id in the basic_filter (other predicates are available, see documentation)
DECLARE
cur sys_refcursor;
BEGIN
OPEN cur FOR
SELECT VALUE(P)
FROM TABLE(
dbms_sqltune.select_workload_repository(begin_snap=>43160, end_snap=>43238,basic_filter=>'sql_id = ''469q6xtwn590n''',attribute_list=>'ALL')
) p;
DBMS_SQLTUNE.LOAD_SQLSET( sqlset_name=> 'MySTS469q6xtwn590n', populate_cursor=>cur);
CLOSE cur;
END;
/
-- Load desired plan from STS as SQL Plan Baseline
-- Filter explicitly for the plan_hash_value here if you want
DECLARE
my_plans pls_integer;
BEGIN
my_plans := DBMS_SPM.LOAD_PLANS_FROM_SQLSET(
sqlset_name => 'MySTS469q6xtwn590n', 
basic_filter=>'plan_hash_value = ''2556372047'''
);
END;
/

-- show grants to user
select dbms_metadata.get_ddl( 'USER', 'REP' ) from dual;
select dbms_metadata.get_granted_ddl( 'SYSTEM_GRANT', 'REP' ) from dual;
select dbms_metadata.get_granted_ddl( 'OBJECT_GRANT', 'REP' ) from dual;
select dbms_metadata.get_granted_ddl( 'ROLE_GRANT', 'REP' ) from dual;
select dbms_metadata.get_granted_ddl( 'TABLESPACE_QUOTA', 'REP') from dual;

-- DB up time
SELECT TO_CHAR (startup_time, 'dd-mon-yyyy hh24:mi:ss') start_time from V$instance;

--The following query prints out the history of execution plans recorded in the AWR for a particular SQL statement identified by its SQL ID.

set pagesize 1000
set linesize 200
column begin_interval_time format a20
column milliseconds_per_execution format 999999990.999
column rows_per_execution format 999999990.9
column buffer_gets_per_execution format 999999990.9
column disk_reads_per_execution format 999999990.9
break on begin_interval_time skip 1

SELECT
  to_char(s.begin_interval_time,'mm/dd hh24:mi')
    AS begin_interval_time,
  ss.plan_hash_value,
  ss.executions_delta,
  CASE
    WHEN ss.executions_delta > 0
    THEN ss.elapsed_time_delta/ss.executions_delta/1000
    ELSE ss.elapsed_time_delta
  END AS milliseconds_per_execution,
  CASE
    WHEN ss.executions_delta > 0
    THEN ss.rows_processed_delta/ss.executions_delta
    ELSE ss.rows_processed_delta
  END AS rows_per_execution,
  CASE
    WHEN ss.executions_delta > 0
    THEN ss.buffer_gets_delta/ss.executions_delta
    ELSE ss.buffer_gets_delta
  END AS buffer_gets_per_execution,
  CASE
    WHEN ss.executions_delta > 0
    THEN ss.disk_reads_delta/ss.executions_delta
    ELSE ss.disk_reads_delta
  END AS disk_reads_per_execution
FROM sys.wrh$_sqlstat ss
INNER JOIN sys.wrm$_snapshot s ON s.snap_id = ss.snap_id
WHERE ss.sql_id = '&sql_id'
AND ss.buffer_gets_delta > 0
ORDER BY s.snap_id, ss.plan_hash_value;

-- additional archive log destination
SQL> alter system set log_archive_dest_3='location=/';
SQL> alter system set log_archive_dest_state_3=ALTERNATE;
sql> alter system set log_archive_dest_1='location=/ alternate=log_archive_dest_3';
SQL> alter system set log_archive_dest_state_1=enable;
SQL> alter system set log_archive_dest_state_3=ALTERNATE;

-- memory monitoring
select * from v$sga_dynamic_components;
SELECT st.pool,st.name,st.bytes/1024/1024 mb from v$sgastat st ORDER BY BYTES DESC;
select * from v$parameter where lower(name) like '%sga%';
SELECT * from v$sgastat where lower(name)='free memory' ORDER BY BYTES DESC;

-- hidden parameters
select a.ksppinm name, b.ksppstvl value,b.ksppstdf deflt,
decode (a.ksppity, 1,
'boolean', 2,
'string', 3,
'number', 4,
'file', a.ksppity) type, a.ksppdesc description
from
sys.x$ksppi a,
sys.x$ksppcv b
where   a.indx = b.indx
and
a.ksppinm like '\_%' escape '\'
order by name;

'
-- SRC_PLAN
select * from DBA_RSRC_PLAN_DIRECTIVES where plan='ETL_PLAN';
select * from DBA_RSRC_CONSUMER_GROUP_PRIVS where grantee='STG';
select * from DBA_RSRC_GROUP_MAPPINGS where value='STG';
select username,initial_rsrc_consumer_group from dba_users where username='STG';
select * from V$RSRC_PLAN;
select * from V$RSRC_SESSION_INFO where active='TRUE' and state<>'NOT MANAGED';
select * from v$session where status ='ACTIVE' and type <>'BACKGROUND';
DBMS_RESOURCE_MANAGER_PRIVS.GRANT_SWITCH_CONSUMER_GROUP ('REP_TECH','DWH_GROUP',FALSE);
DBMS_RESOURCE_MANAGER.SET_INITIAL_CONSUMER_GROUP ('REP_TECH','DWH_GROUP');
--sqlplus output
set long 1000000 
set longchunksize 32000 
set linesize 32000 
set trimspool on  
set heading off  
set pages 0  
set newpage none  
set embedded on  
set tab off  
--blocking session
# blocking_session
SELECT
s.username,
s.sql_id,
   s.blocking_session, 
   s.sid, 
   s.serial#, 
   s.event,
   s.seconds_in_wait
FROM
   v$session s
WHERE
   blocking_session IS NOT NULL
   order by 7 desc;
   
   SELECT
s.username,
s.sql_id,
   s.blocking_session, 
   s.sid, 
   s.serial#, 
   s.event,
   s.seconds_in_wait
   ,sb.program blocking_program
FROM
   v$session s, v$session sb
WHERE
   s.blocking_session IS NOT NULL
   and 
   lower(s.event) not like '%px%'
   and sb.sid=s.blocking_session
   order by 7 desc;
   
#TBS usage in time
select NAME,RTIME,TABLESPACE_SIZE/1024/1024,TABLESPACE_MAXSIZE/1024/1024,TABLESPACE_USEDSIZE/1024/1024 from dba_hist_tbspc_space_usage,v$tablespace where TABLESPACE_ID=TS# order by 1,2;

--sql logging error
set errorlogging on identifier my_session_identifier
select * fom dual;
spool sperror.log
select timestamp, username, script, statement, message from sperrorlog where sys.identifier = 'my_session_identifier';
spool off

--archive log list
archive log list


--locked objects
SELECT d.OBJECT_ID, d.OBJECT_NAME,d.SUBOBJECT_NAME, l.SESSION_ID, l.ORACLE_USERNAME, l.LOCKED_MODE
from   v$locked_object l, dba_objects d
where  d.OBJECT_ID=l.OBJECT_ID;
--and d.OBJECT_NAME='STG_PRP_AAB_MIG_7D_PREV_TMP';


-- unlock user
select 'alter user '||name||' identified by values '''||password||''';' from user$ where spare4 is null and password is not null and name='DBSNMP'
union
select 'alter user '||name||' identified by values '''||spare4||';'||password||''';' from user$ where spare4 is not null and password is not null and name='DBSNMP';

''
--segment advisor
SELECT 
'Segment Advice --------------------------'|| chr(10) || 
'TABLESPACE_NAME : ' || tablespace_name || chr(10) || 
'SEGMENT_OWNER : ' || segment_owner || chr(10) || 
'SEGMENT_NAME : ' || segment_name || chr(10) || 
'ALLOCATED_SPACE : ' || allocated_space || chr(10) || 
'RECLAIMABLE_SPACE: ' || reclaimable_space || chr(10) || 
'RECOMMENDATIONS : ' || recommendations || chr(10) || 
'SOLUTION 1 : ' || c1 || chr(10) || 
'SOLUTION 2 : ' || c2 || chr(10) || 
'SOLUTION 3 : ' || c3 Advice 
FROM 
TABLE(dbms_space.asa_recommendations('FALSE', 'FALSE', 'FALSE')) 

--execute some command 
set SERVEROUTPUT ON
declare
v_sql varchar2(2000);
begin
for v in (select sid,SERIAL# from v$session where lower(status)='inactive' and username<>'SYS')loop
v_sql := ('alter system DISCONNECT session '||chr(39)||v.sid||','||v.serial#||chr(39)||' IMMEDIATE');
begin
--execute immediate v_sql;
DBMS_OUTPUT.PUT_LINE(v_sql);
exception
when others then null;
end;
end loop;
end;

--locked_object
SELECT s.SID, username U_NAME, owner OBJ_OWNER,
object_name, object_type, s.osuser,
DECODE(l.block,
0, 'Not Blocking',
1, 'Blocking',
2, 'Global') STATUS,
DECODE(v.locked_mode,
0, 'None',
1, 'Null',
2, 'Row-S (SS)',
3, 'Row-X (SX)',
4, 'Share',
5, 'S/Row-X (SSX)',
6, 'Exclusive', TO_CHAR(lmode)
) MODE_HELD
FROM gv$locked_object v, dba_objects d,
gv$lock l, gv$session s
WHERE v.object_id = d.object_id
AND (v.object_id = l.id1)
AND v.session_id = s.sid
ORDER BY username, session_id;

--select partition interval
with date_partitions as
  (select dbms_xmlgen.getxmltype('
select p.table_owner, 
       p.table_name, 
       p.high_value,
       p.partition_name
from   dba_part_key_columns k, 
       dba_tab_cols c, 
       dba_tab_partitions p
where  k.owner = c.owner
and    k.column_name = c.column_name
and    k.name = c.table_name
and    k.owner = p.table_owner
and    k.name = p.table_name
and    p.table_name=''FCT_RTC_FLOAT_MONTH''
and    (c.data_type = ''DATE'' or 
        c.data_type like ''TIMESTAMP%'')') 
          as xml
   from   dual)
SELECT  x.*
FROM    date_partitions p, 
        xmltable('/ROWSET/ROW'
          passing p.xml
          columns table_owner varchar2(30) 
                    path '/ROW/TABLE_OWNER',
                  table_name varchar2(30) 
                    path '/ROW/TABLE_NAME',
                  high_value varchar2(30) 
                    path '/ROW/HIGH_VALUE',
                  partition_name varchar2(30) 
                    path '/ROW/PARTITION_NAME'  
         ) x
where   to_date(substr(x.high_value,
                     instr(high_value, '''')+2,
                     19),
              'yyyy-mm-dd hh24:mi:ss') between to_date('01.11.2015','dd-mm-yyyy') and to_date('05.02.2016','dd-mm-yyyy')
			  
--index usage
select 
   u.name "owner",
   io.name "index_name",
   t.name "table_name",
   decode(bitand(i.flags, 65536), 0, 'no', 'yes') "monitoring",
   decode(bitand(nvl(ou.flags,0), 1), 0, 'no', 'yes') "used",
   ou.start_monitoring "start_monitoring",
   ou.end_monitoring "end_monitoring"
from 
   sys.obj$ io, 
   sys.obj$ t, 
   sys.ind$ i, 
   sys.object_usage ou, 
   sys.user$ u
where 
   t.obj# =  i.bo#
and 
   io.owner# = u.user#
and 
   io.obj# = i.obj#
and 
   lower(u.name) not in ('sys','system')
and 
   i.obj# = ou.obj#(+); 			  
 --get link ddl
 SELECT DBMS_METADATA.GET_DDL('DB_LINK',a.db_link,a.owner) FROM dba_db_links a;
 --DB size
 SELECT a.data_size + b.temp_size + c.redo_size + d.controlfile_size
"total_size in GB"
FROM (SELECT SUM (bytes) / 1024 / 1024/1024 data_size FROM dba_data_files) a,
(SELECT NVL (SUM (bytes), 0) / 1024 / 1024/1024 temp_size
FROM dba_temp_files) b,
(SELECT SUM (bytes) / 1024 / 1024/1024 redo_size FROM sys.v_$log) c,
(SELECT SUM (BLOCK_SIZE * FILE_SIZE_BLKS) / 1024 / 1024/1024
controlfile_size
FROM v$controlfile) d;
--tbs space
select tablespace_name, used_percent from dba_tablespace_usage_metrics where used_percent > 90;

--Procedure to check if a tablespace set is transportable or not
set serveroutput on size 1000000
declare 
   v_violations varchar2(2000);
cursor v_violations_cur is 
select * from transport_set_violations;
begin
   dbms_tts.transport_set_check(
      ts_list => 'DTRF_20150201',
      incl_constraints => TRUE,
      full_check => TRUE);
open v_violations_cur;
    if v_violations_cur%isopen then
       loop
          fetch v_violations_cur into v_violations;
          exit when v_violations_cur%notfound;
          dbms_output.put_line(
             a => 'Violations found: '||v_violations);
       end loop;
    end if;
close v_violations_cur;
end;
--merge partitions
set serveroutput on size 1000000
declare 
bdt varchar2(10);
begin
  for i in (select table_owner||'.'||table_name tonr,partition_name 
    from dba_tab_partitions 
    where table_name='FCT_USAGE_PREP_OMMS_N' and table_owner='DWH' and partition_name like 'P2013%' and num_rows=0
    order by 2)
   loop
      dbms_output.put_line('ALTER TABLE '||i.tonr||' MERGE PARTITIONS '||bdt||','||i.partition_name||' INTO PARTITION '||i.partition_name||' tablespace DDWH;');
      bdt:=i.partition_name;
   end loop;  
  
end;

-- move objects
select a.n ||
case 
when mod(rownum,30) = 0 then  chr(10) || 'alter system flush shared_pool;'
end b
from
(
select 'ALTER TABLE '||owner ||'.'||table_name ||' MOVE PARALLEL 8 ;' n
from dba_tables where partitioned='NO' and tablespace_name = &tbs
union all
select 'ALTER TABLE '||table_owner ||'.'||table_name ||' MOVE SUBPARTITION '||subpartition_name||' PARALLEL 8;' n
from dba_tab_subpartitions where tablespace_name=&tbs
union all
select 'ALTER TABLE '||table_owner ||'.'||table_name ||' MOVE PARTITION '||partition_name||' PARALLEL 8;' n
from dba_tab_partitions where tablespace_name=&tbs and composite='NO'
union all
select 'ALTER TABLE '||owner ||'.'||table_name ||' MOVE lob('||column_name||') store as (TABLESPACE '||&tbs||') PARALLEL 8;' 
from dba_lobs dl where TABLESPACE_NAME=&tbs and partitioned='NO'
union all
select 'ALTER TABLE '||table_owner ||'.'||table_name ||' MOVE PARTITION '||partition_name||' lob('||column_name||') store as (TABLESPACE '||&tbs||') PARALLEL 8;' 
from dba_lob_partitions  where TABLESPACE_NAME=&tbs and composite='NO'
union all
select 'ALTER TABLE '||table_owner ||'.'||table_name ||' MOVE PARTITION '||subpartition_name||' lob('||column_name||') store as (TABLESPACE '||&tbs||') PARALLEL 8;' 
from dba_lob_subpartitions  where TABLESPACE_NAME=&tbs
union all
select 'ALTER INDEX ' || owner || '.' || index_name  || ' rebuild PARALLEL 8;' n
 from dba_indexes 
where tablespace_name=&tbs and partitioned = 'NO' and index_name not like 'BIN$%'
union all
select 'ALTER INDEX ' || index_owner || '.' || index_name  || ' rebuild partition '||partition_name||' PARALLEL 8;' n
 from dba_ind_partitions
 where tablespace_name=&tbs and index_name not like 'BIN$%' and composite='NO'
union all
select 'ALTER INDEX ' || index_owner || '.' || index_name  || ' rebuild subpartition '||subpartition_name||' PARALLEL 8;' n
 from dba_ind_subpartitions
 where tablespace_name=&tbs and index_name not like 'BIN$%' 
) a;

-- ts_free_space
SELECT tablespace_name,
       size_mb,
       free_mb,
       max_size_mb,
       max_free_mb,
       TRUNC((max_free_mb/max_size_mb) * 100) AS free_pct,
       RPAD(' '|| RPAD('X',ROUND((max_size_mb-max_free_mb)/max_size_mb*10,0), 'X'),11,'-') AS used_pct
FROM   (
        SELECT a.tablespace_name,
               b.size_mb,
               a.free_mb,
               b.max_size_mb,
               a.free_mb + (b.max_size_mb - b.size_mb) AS max_free_mb
        FROM   (SELECT tablespace_name,
                       TRUNC(SUM(bytes)/1024/1024) AS free_mb
                FROM   dba_free_space
                GROUP BY tablespace_name) a,
               (SELECT tablespace_name,
                       TRUNC(SUM(bytes)/1024/1024) AS size_mb,
                       TRUNC(SUM(GREATEST(bytes,maxbytes))/1024/1024) AS max_size_mb
                FROM   dba_data_files
                GROUP BY tablespace_name) b
        WHERE  a.tablespace_name = b.tablespace_name
       )
ORDER BY 3 desc;
+ recycle
select sum(RC.space*(select value from v$parameter where lower(name)='db_block_size')/1024/1024) mb,rc.ts_name from dba_recyclebin rc group by rc.ts_name order by 1 desc;
select sum(bytes)/1024/1024 mb,TABLESPACE_NAME from DBA_SEGMENTS where segment_name like 'BIN%' group by TABLESPACE_NAME order by 1 desc;
--sash event wait time
select en.name, sio.* from SASH.SASH_IO_SYSTEM_EVENT sio, V$EVENT_NAME en where sio.EVENT_ID=en.EVENT_ID;

--temp space usage
SELECT   b.TABLESPACE
       , b.segfile#
       , b.segblk#
       , ROUND (  (  ( b.blocks * p.VALUE ) / 1024 / 1024 ), 2 ) size_mb
       , a.SID
       , a.serial#
       , a.username
       , a.osuser
       , a.program
       , a.status
       , a.LOGON_TIME
       , a.SQL_EXEC_START
    FROM v$session a
       , v$sort_usage b
       , v$process c
       , v$parameter p
   WHERE p.NAME = 'db_block_size'
     AND a.saddr = b.session_addr
     AND a.paddr = c.addr
ORDER BY 4 desc;
-- kill session
select 'alter system disconnect session '||chr(39)|| sid ||','|| serial# ||chr(39)|| ' immediate;' from v$session where username='BIIS_CIS';
-- kill old sessions
select 'alter system disconnect session '||chr(39)|| sid ||','|| serial# ||chr(39)|| ' immediate;' 
from v$session where 
status='INACTIVE' 
and username<>'SYS' 
and type<>'BACKGROUND'
and (PREV_EXEC_START<sysdate-1 or PREV_EXEC_START is null) 
and logon_time <sysdate-1 and (SQL_EXEC_START is null or SQL_EXEC_START<sysdate-1) 
;
-- fragmented tables
select 
owner,
   table_name,round((blocks*16),2)/1024/1024 "size (gb)" , 
   round((num_rows*avg_row_len/1024),2)/1024/1024 "actual_data (gb)",
   (round((blocks*16),2) - round((num_rows*avg_row_len/1024),2))/1024/1024 "wasted_space (gb)"
from 
   dba_tables
where 
   (round((blocks*16),2) > round((num_rows*avg_row_len/1024),2))
order by 5 desc;

-- redo generation
SELECT s.sid, s.serial#, s.username, s.program, 
t.used_ublk, t.used_urec
FROM v$session s, v$transaction t
WHERE s.taddr = t.addr
ORDER BY 5 desc, 
6 desc;

--sql error code
set SERVEROUTPUT on
BEGIN
 DBMS_OUTPUT.PUT_LINE(SQLERRM(-01775));
END;

--addm report for 10g
select owner,task_name, 
       dbms_advisor.get_task_report
       (t.task_name,'TEXT','TYPICAL','ALL',t.owner) as ADDM_report
                     from dba_advisor_tasks t
                    where task_id =
                          (select max(t.task_id)
                             from dba_advisor_tasks t, dba_advisor_log l
                            where t.task_id = l.task_id
                              and t.advisor_name = 'ADDM'
                              and l.status = 'COMPLETED');
-- trace trigger
create or replace TRIGGER TRACE_DWHREAD
AFTER LOGON ON DATABASE
BEGIN
    IF USER = 'DWHREAD'
  THEN
    begin
    dbms_session.set_identifier('dwhread_trace');
    end;
    execute immediate 'alter session set TIMED_STATISTICS=true';
    execute immediate 'alter session set events ''10046 trace name context forever, level 12''';
  END IF;
EXCEPTION
WHEN OTHERS THEN
NULL;
END;

trcsess output=dwhread.trc clientid=dwhread_trace *.trc
tkprof dwhread.trc dwhread.out explain=perfstat waits=yes sort=exeela

ALTER SYSTEM SET EVENTS 'sql_trace [sql:&&sql_id] bind=true, wait=true';
alter SYSTEM set events 'sql_trace off';


--audit
select * from DBA_AUDIT_OBJECT; --displays audit trail records for all objects in the database
select * from DBA_AUDIT_POLICIES; --describes all fine-grained auditing policies in the database
select * from DBA_AUDIT_POLICY_COLUMNS; --describes all fine-grained auditing policy columns in the database
select * from DBA_AUDIT_SESSION; --displays all audit trail records concerning CONNECT and DISCONNECT
select * from DBA_AUDIT_STATEMENT; --displays audit trail records for all GRANT, REVOKE, AUDIT, NOAUDIT, and ALTER SYSTEM statements in the database
select * from DBA_AUDIT_TRAIL; --displays all standard audit trail entries
select * from DBA_FGA_AUDIT_TRAIL; --displays all audit records for fine-grained auditing
select * from DBA_PRIV_AUDIT_OPTS; --describes current system privileges being audited across the system and by user;
select * from DBA_OBJ_AUDIT_OPTS; -- describes auditing options on all objects
select * from DBA_AUDIT_EXISTS; --displays audit trail entries produced by AUDIT EXISTS and AUDIT NOT EXISTS
select * from DBA_COMMON_AUDIT_TRAIL; --displays all standard and fine-grained audit trail entries, mandatory and SYS audit
select * from DBA_STMT_AUDIT_OPTS; --describes current system auditing options across the system and by user
-- user with last logon time
alter session set nls_date_format='yyyymmdd_hh24mi';
select max(timestamp) as "logon_time(yyyymmdd_hh24mi)" ,username from DBA_AUDIT_SESSION where action_name='LOGON' and username is not null group by username order by 2;

select du.username,du.account_status,to_char(a.last_conn,'dd.mm.yyyy hh24:mi:ss') "last logon"
from dba_users du,(select /*+ parallel (t,4)*/ userid,max(ntimestamp#) last_conn from aud$ t  where action#=100 group by userid) a
where du.username=a.userid (+)

--find virtual index
select do.owner,do.object_name, do.object_type,sysind.flags
from dba_objects do, sys.ind$ sysind
where do.object_id = sysind.obj#
and bitand(sysind.flags,4096)=4096;

--pga usage
SELECT p.spid,p.pid,s.sid,s.serial#,s.status,p.pga_alloc_mem/1024/1024 "pga mem in mb",s.username,s.osuser,s.program FROM v$process p,v$session s WHERE s.paddr ( + ) = p.addr Order by p.pga_alloc_mem desc;

--unusable indexes
set serveroutput on size unlimited

BEGIN
	FOR x IN
	(
		SELECT 'ALTER INDEX "'||OWNER||'"."'||INDEX_NAME||'" REBUILD ONLINE PARALLEL 8' comm
		FROM    dba_indexes
		WHERE   status = 'UNUSABLE'
		UNION ALL
		SELECT 'ALTER INDEX "'||index_owner||'"."'||index_name||'" REBUILD PARTITION '||partition_name||' ONLINE PARALLEL 8'
		FROM    dba_ind_PARTITIONS
		WHERE   status = 'UNUSABLE'
		UNION ALL
		SELECT 'ALTER INDEX "'||index_owner||'"."'||index_name||'" REBUILD SUBPARTITION '||subpartition_name||' ONLINE PARALLEL 8'
		FROM    dba_ind_SUBPARTITIONS
		WHERE   status = 'UNUSABLE'
	)
	LOOP
		dbms_output.put_line(x.comm);
		EXECUTE immediate x.comm;
	END LOOP;
END;
/

--logon trigger
CREATE OR REPLACE TRIGGER SYSTEM.LOGON_DENY
AFTER LOGON
ON DATABASE
declare
OSUSER varchar2 (200);
HOSTNAME varchar2 (200);
begin
select sys_context ('USERENV', 'OS_USER') into OSUSER from dual;
select sys_context ('USERENV', 'HOST') into HOSTNAME from dual;
if OSUSER in ('HR','SCOTT','SALES')
and HOSTNAME in ('PC_USER1','PC_USER2')
then
raise_application_error(-20001,'Denied!  You are not allowed to logon from host '||HOSTNAME|| ' using '|| OSUSER);
end if;
end;

--parallel count
SELECT ps.QCSID, ps.SID, ps.INST_ID "Inst", ps.SERVER_GROUP "Group", ps.SERVER_SET "Set",
  ps.DEGREE "Degree", ps.REQ_DEGREE "Req Degree" , vs.USERNAME ,vs.sql_id
FROM GV$PX_SESSION ps,v$session vs
where vs.sid=ps.sid
ORDER BY ps.sid;


-- split partitions

select * from dba_tab_partitions where table_owner='STG' and table_name='STG_SUBS_TRAF_DIRECT'; --DSTG20200302

ALTER TABLE STG.STG_SUBS_TRAF_DIRECT
SPLIT PARTITION P20200303 AT (TO_DATE(' 2020-03-03 00:00:00', 'SYYYY-MM-DD HH24:MI:SS', 'NLS_CALENDAR=GREGORIAN'))
INTO (PARTITION P20200302 tablespace DSTG,
PARTITION P20200303);

set SERVEROUTPUT ON
declare
        std date := to_date('01012010','dd.mm.yyyy');
        fdt date := to_date('01122011','dd.mm.yyyy');
        i number:=0;
        sqltxt varchar2(1000);
        begin
        while std < fdt loop
        dbms_output.put_line('alter table DWH.FCT_INVOICE_ITEM split PARTITION P201112 at (TO_DATE('||chr(39)||to_char(add_months(std,1),'yyyy-mm-dd')||' 00:00:00'||chr(39)||
        ','||chr(39)||'SYYYY-MM-DD HH24:MI:SS'||chr(39)||')) into (PARTITION P'|| to_char(std,'YYYYMM') ||' tablespace DINV_'||to_char(std,'YYYY')||'12, PARTITION P201112);');
        std:= add_months(std,1);
--        if i=30 then
--        dbms_output.put_line('alter system flush shared_pool;');
--         i:=0;
--        else 
 --        i:=i+1;
--        end if;
        end loop;
        end;
		
-- trace plan stats
alter session set statistics_level=all;
/*+ GATHER_PLAN_STATISTICS */
select * from V$SQL_PLAN_STATISTICS_ALL where sql_id='0m1cduz1dh170';
select * from table(DBMS_XPLAN.DISPLAY_CURSOR('0m1cduz1dh170',null,'advanced ALLSTATS LAST'));
alter session set events 'sql_trace[sql:33gz0nab8xv39]';
SELECT * FROM table(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT=>'advanced ALLSTATS LAST'));

-- parallel processes
select px.sid,px.degree,px.req_degree, vs.program,vs.sql_id,vs.status from V$PX_SESSION px, v$session vs where px.sid=vs.sid and vs.username='MOZ_SUZ';
select * from v$resource_limit where lower(resource_name)='parallel_max_servers';

-- tbs space advisor
DECLARE
  l_object_id  NUMBER;
BEGIN
  -- Create a segment advisor task for the SCOTT.TABLE_NOTES_LOG table.
  DBMS_ADVISOR.create_task (
    advisor_name      => 'Segment Advisor',
    task_name         => 'SYSAUX_CHK',
    task_desc         => 'Segment Advisor For SYSAUX_CHK');

  DBMS_ADVISOR.create_object (
    task_name   => 'SYSAUX_CHK',
    object_type => 'TABLESPACE',
    attr1       => 'SYSAUX',
    attr2       => NULL,
    attr3       => NULL,
    attr4       => 'null',
    attr5       => NULL,
    object_id   => l_object_id);

  DBMS_ADVISOR.set_task_parameter (
    task_name => 'SYSAUX_CHK',
    parameter => 'RECOMMEND_ALL',
    value     => 'TRUE');
 
  DBMS_ADVISOR.execute_task(task_name => 'SYSAUX_CHK');
  end;
-- table space advisor
DECLARE
  l_object_id  NUMBER;
BEGIN
  -- Create a segment advisor task for the SCOTT.TABLE_NOTES_LOG table.
  DBMS_ADVISOR.create_task (
    advisor_name      => 'Segment Advisor',
    task_name         => 'T_NOTES_LOG_SEG_ADV',
    task_desc         => 'Segment Advisor For TABLE_NOTES_LOG');

  DBMS_ADVISOR.create_object (
    task_name   => 'T_NOTES_LOG_SEG_ADV',
    object_type => 'TABLE',
    attr1       => 'SA', 
    attr2       => 'TABLE_NOTES_LOG', 
    attr3       => NULL, 
    attr4       => 'null',
    attr5       => NULL,
    object_id   => l_object_id);

  DBMS_ADVISOR.set_task_parameter (
    task_name => 'T_NOTES_LOG_SEG_ADV',
    parameter => 'RECOMMEND_ALL',
    value     => 'TRUE');
 
  DBMS_ADVISOR.execute_task(task_name => 'T_NOTES_LOG_SEG_ADV');
  end;
-- space advisor watch
  SELECT *
FROM   dba_advisor_findings f
       JOIN dba_advisor_objects o ON f.object_id = o.object_id AND f.task_name = o.task_name
WHERE  f.task_name IN ('T_NOTES_LOG_SEG_ADV')
ORDER BY f.task_name, f.impact DESC;

--HANG ANALYSIS;
sqlplus '/ as sysdba'
If there are problems making this connection then in 10gR2 and above, the sqlplus "preliminary connection" can be used :

sqlplus -prelim '/ as sysdba'

--Hanganalyze

sqlplus '/ as sysdba'
oradebug setmypid
oradebug unlimit
oradebug hanganalyze 3
-- Wait one minute before getting the second hanganalyze
oradebug hanganalyze 3
oradebug tracefile_name
exit

--Systemstate

sqlplus '/ as sysdba'
oradebug setmypid
oradebug unlimit
oradebug dump systemstate 258
oradebug dump systemstate 258
oradebug tracefile_name
exit

--add partition
exec OP_USER.SPACE_MGMT.add_partition('DWH', 'FCT_BEEPCALL', TO_DATE('2018-09-07 00:00:00', 'YYYY-MM-DD HH24:MI:SS'));
exec op_user.space_mgmt.add_partition('DWH','FCT_BEEPCALL',add_months(trunc(sysdate,'mm'),1));

-- add partition
exec op_user.space_mgmt.add_partition('ETL','STG_ACTIVE_ABON_BASE_DAILY',add_months(trunc(sysdate,'mm'),1));

-- avg service time
select
       n.name event,
       m.wait_count  cnt,
       10*m.time_waited ms,
       nvl(round(10*m.time_waited/nullif(m.wait_count,0),3) ,0) avg_ms
  from v$eventmetric m,
       v$event_name n
  where m.event_id=n.event_id
        and (
              wait_class_id= 1740759767 --  User I/O 
                   or
              wait_class_id= 4108307767 --  System I/O  
             )
        and m.wait_count > 0 ;
		
--undo consumer
select s.sid,s.username,t.used_urec,t.used_ublk
from v$session s, v$transaction t
where s.saddr = t.ses_addr
order by t.used_ublk desc;

-- datafile gtowth trend
select to_char(CREATION_TIME,'RRRR') year, to_char(CREATION_TIME,'MM') month, round(sum(bytes)/1024/1024/1024) GB
from   v$datafile
group by  to_char(CREATION_TIME,'RRRR'),   to_char(CREATION_TIME,'MM')
order by   1, 2;

-- database session activity
Select TO_CHAR(m.end_time,'DD-MON-YYYY HH24:MI:SS') e_dttm, -- Interval End Time
m.intsize_csec/100 ints, -- Interval size in sec
s.username usr,
m.session_id sid,
m.session_serial_num ssn,
ROUND(m.cpu) cpu100, -- CPU usage 100th sec
m.physical_reads prds, -- Number of physical reads
m.logical_reads lrds, -- Number of logical reads
m.pga_memory pga, -- PGA size at end of interval
m.hard_parses hp,
m.soft_parses sp,
m.physical_read_pct prp,
m.logical_read_pct lrp,
s.sql_id
from v$sessmetric m, v$session s
where (m.physical_reads > 100
or m.cpu > 100
or m.logical_reads > 100)
and m.session_id = s.sid
and m.session_serial_num = s.serial#
order by m.physical_reads DESC, m.cpu DESC, m.logical_reads DESC;

-- redo log work
select s.sid, n.name, s.value, sn.username, sn.program, sn.type, sn.module
from v$sesstat s 
  join v$statname n on n.statistic# = s.statistic#
  join v$session sn on sn.sid = s.sid
where name like '%redo entries%'
order by value desc;

SELECT 
to_char(first_time,'YYYY-MON-DD') day,
to_char(sum(decode(to_char(first_time,'HH24'),'00',1,0)),'999') "00",
to_char(sum(decode(to_char(first_time,'HH24'),'01',1,0)),'999') "01",
to_char(sum(decode(to_char(first_time,'HH24'),'02',1,0)),'999') "02",
to_char(sum(decode(to_char(first_time,'HH24'),'03',1,0)),'999') "03",
to_char(sum(decode(to_char(first_time,'HH24'),'04',1,0)),'999') "04",
to_char(sum(decode(to_char(first_time,'HH24'),'05',1,0)),'999') "05",
to_char(sum(decode(to_char(first_time,'HH24'),'06',1,0)),'999') "06",
to_char(sum(decode(to_char(first_time,'HH24'),'07',1,0)),'999') "07",
to_char(sum(decode(to_char(first_time,'HH24'),'08',1,0)),'999') "0",
to_char(sum(decode(to_char(first_time,'HH24'),'09',1,0)),'999') "09",
to_char(sum(decode(to_char(first_time,'HH24'),'10',1,0)),'999') "10",
to_char(sum(decode(to_char(first_time,'HH24'),'11',1,0)),'999') "11",
to_char(sum(decode(to_char(first_time,'HH24'),'12',1,0)),'999') "12",
to_char(sum(decode(to_char(first_time,'HH24'),'13',1,0)),'999') "13",
to_char(sum(decode(to_char(first_time,'HH24'),'14',1,0)),'999') "14",
to_char(sum(decode(to_char(first_time,'HH24'),'15',1,0)),'999') "15",
to_char(sum(decode(to_char(first_time,'HH24'),'16',1,0)),'999') "16",
to_char(sum(decode(to_char(first_time,'HH24'),'17',1,0)),'999') "17",
to_char(sum(decode(to_char(first_time,'HH24'),'18',1,0)),'999') "18",
to_char(sum(decode(to_char(first_time,'HH24'),'19',1,0)),'999') "19",
to_char(sum(decode(to_char(first_time,'HH24'),'20',1,0)),'999') "20",
to_char(sum(decode(to_char(first_time,'HH24'),'21',1,0)),'999') "21",
to_char(sum(decode(to_char(first_time,'HH24'),'22',1,0)),'999') "22",
to_char(sum(decode(to_char(first_time,'HH24'),'23',1,0)),'999') "23"
from
v$log_history
GROUP by 
to_char(first_time,'YYYY-MON-DD');

-- statspack serial
SELECT 'define begin_snap='||snap_id||''|| chr(13) || 
' define end_snap='||(snap_id+1)||''|| chr(13) ||
' define report_name=spreport_'||snap_id||'.log'|| chr(13) ||
' @?/rdbms/admin/spreport' FROM perfstat.STATS$SNAPSHOT where snap_id between 38287 and 38297 order by 1;

--PSU version
select * from registry$history;


--SET_TABLE_STATS
https://oraganism.wordpress.com/2011/03/21/dbms_stats-set_table_stats-and-statistic-staleness/
https://docs.oracle.com/cd/E11882_01/appdev.112/e40758/d_stats.htm#ARPLS68666
DBMS_STATS.SET_TABLE_STATS

-- archive log size for day
SELECT TRUNC(completion_time)  "Generation Date" ,
   round(SUM(blocks*block_size)/1048576,0) "Total for the Day in MB"
FROM gv$archived_log
GROUP BY TRUNC(completion_time)
ORDER BY TRUNC(completion_time);