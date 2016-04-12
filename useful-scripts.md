-- sqlplus output
set wrap off line 200 pagesize 4000

-- Find session
select ss.sid from v$session ss, v$process pp where ss.paddr=pp.addr and pp.spid='30692';
select pp.spid from v$session ss, v$process pp where ss.paddr=pp.addr and ss.sid='153 ';

-- Text and binds
select * from DBA_HIST_SQLTEXT where sql_id='b8wvun2ga4x1k';
select * from dba_hist_sqlbind where sql_id='7hwb0mssc3jry' order by last_captured desc nulls last;

--locked objects
select * from V$LOCKED_OBJECT vl, dba_objects do where vl.object_id=do.object_id  and lower(do.object_name)=

-- DDL History
select * from sys.DDL_WATCH_LOG

--change user in current session
ALTER SESSION SET CURRENT_SCHEMA=DEV_REF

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
ownname => 'TBSAPPO', 
tabname => 'DVC_TRX_REPOS',
cascade => true,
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
ALTER SESSION SET STATISTICS_LEVEL=ALL;
ALTER SESSION SET TRACEFILE_IDENTIFIER = "IDX_REBUILD";
ALTER SESSION SET sql_trace=TRUE;
sql-query
ALTER SESSION SET sql_trace=FALSE;
ALTER SESSION SET STATISTICS_LEVEL=TYPICAL;
tkprof /u02/app/CWDB/diag/rdbms/cwdb/CWDB/trace/ unusable_index.txt explain=sys waits=yes sort=exeela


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
alter session set nls_date_format='dd.mm.yyyy HH24:MI:SS';
alter session set NLS_LANGUAGE='AMERICAN';
alter session set NLS_TERRITORY='AMERICA';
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
   s.blocking_session, 
   s.sid, 
   s.serial#, 
   s.seconds_in_wait
FROM
   v$session s
WHERE
   blocking_session IS NOT NULL;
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
--and d.OBJECT_NAME='TABLE_X_EXTERNAL_INTERACT';


-- unlock user
select 'alter user '||name||' identified by values '''||password||''';' from user$ where spare4 is null and password is not null
union
select 'alter user '||name||' identified by values '''||spare4||';'||password||''';' from user$ where spare4 is not null and password is not null;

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
 SELECT DBMS_METADATA.GET_DDL(‘DB_LINK’,a.db_link,a.owner) FROM dba_db_links a;
-- sqlplus output
set wrap off line 200 pagesize 4000

-- Find session
select ss.sid from v$session ss, v$process pp where ss.paddr=pp.addr and pp.spid='30692';
select pp.spid from v$session ss, v$process pp where ss.paddr=pp.addr and ss.sid='482 ';

-- Text and binds
select * from DBA_HIST_SQLTEXT where sql_id='b8wvun2ga4x1k';
select * from dba_hist_sqlbind where sql_id='7hwb0mssc3jry' order by last_captured desc nulls last;

--locked objects
select * from V$LOCKED_OBJECT vl, dba_objects do where vl.object_id=do.object_id  and lower(do.object_name)=

-- DDL History
select * from sys.DDL_WATCH_LOG

--change user in current session
ALTER SESSION SET CURRENT_SCHEMA=DEV_REF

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
ownname => 'TBSAPPO', 
tabname => 'DVC_TRX_REPOS',
cascade => true,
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
ALTER SESSION SET STATISTICS_LEVEL=ALL;
ALTER SESSION SET TRACEFILE_IDENTIFIER = "IDX_REBUILD";
ALTER SESSION SET sql_trace=TRUE;
sql-query
ALTER SESSION SET sql_trace=FALSE;
ALTER SESSION SET STATISTICS_LEVEL=TYPICAL;
tkprof /u02/app/CWDB/diag/rdbms/cwdb/CWDB/trace/ unusable_index.txt explain=sys waits=yes sort=exeela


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
alter session set nls_date_format='dd.mm.yyyy HH24:MI:SS';
alter session set NLS_LANGUAGE='AMERICAN';
alter session set NLS_TERRITORY='AMERICA';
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
   s.blocking_session, 
   s.sid, 
   s.serial#, 
   s.seconds_in_wait
FROM
   v$session s
WHERE
   blocking_session IS NOT NULL;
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
--and d.OBJECT_NAME='TABLE_X_EXTERNAL_INTERACT';


-- unlock user
select 'alter user '||name||' identified by values '''||password||''';' from user$ where spare4 is null and password is not null
union
select 'alter user '||name||' identified by values '''||spare4||';'||password||''';' from user$ where spare4 is not null and password is not null;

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