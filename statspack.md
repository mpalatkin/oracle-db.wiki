
--check user
select * from dba_users where username='PERFSTAT';
--check awr parameters
select snap_interval,RETENTION from dba_hist_wr_control;
--check datafiles location
select file_name from dba_data_files;
--create tablespace for statspack
begin
execute immediate ('create tablespace statspack_data
datafile '||chr(39)||'/oracle/data/OSPDB1/statspack_data01.dbf'||chr(39)||' size 100M
autoextend on next 10m maxsize unlimited');
end;
/

--define temp tbs
select property_value from database_properties where property_name ='DEFAULT_TEMP_TABLESPACE';
--install statspack
@?/rdbms/admin/spcreate
"nyb_gKL61a"
--prepare statspack parameter
exec statspack.modify_statspack_parameter(i_snap_level=>7, i_modify_parameter=>'true');
-- create package for auto purge old snapshots
CREATE OR REPLACE PACKAGE sppurpkg
IS
    PROCEDURE purge(in_days_older_than IN INTEGER);
END sppurpkg;
/

CREATE OR REPLACE PACKAGE BODY sppurpkg
IS
    PROCEDURE purge(in_days_older_than IN INTEGER)
    IS
        CURSOR get_snaps(in_days IN INTEGER) IS
            SELECT s.rowid,
                s.snap_id,
                s.dbid,
                s.instance_number
                FROM stats$snapshot s,
                sys.v_$database d,
                sys.v_$instance i
                WHERE s.dbid = d.dbid
                AND s.instance_number = i.instance_number
                AND s.snap_time < TRUNC(SYSDATE) - in_days;
        errcontext VARCHAR2(100);
        errmsg VARCHAR2(1000);
        save_module VARCHAR2(48);
        save_action VARCHAR2(32);
    BEGIN
        errcontext := 'save settings of DBMS_APPLICATION_INFO';
        dbms_application_info.read_module(save_module, save_action);
        dbms_application_info.set_module('perfstat.sppurpkg.PURGE', 'begin');
        errcontext := 'open/fetch get_snaps';
        dbms_application_info.set_action(errcontext);
        FOR x IN get_snaps(in_days_older_than)
        LOOP
            errcontext := 'delete (cascade) STATS$SNAPSHOT';
            dbms_application_info.set_action(errcontext);
            DELETE
                FROM stats$snapshot
                WHERE ROWID = x.rowid;
            errcontext := 'delete "dangling" STATS$SQLTEXT rows';
            dbms_application_info.set_action(errcontext);
            DELETE
                FROM stats$sqltext
                WHERE (old_hash_value, text_subset) not in
                    (SELECT /*+ hash_aj (ss) */ old_hash_value, text_subset
                        FROM stats$sql_summary ss
                    );
            errcontext := 'delete "dangling" STATS$DATABASE_INSTANCE rows';
            dbms_application_info.set_action(errcontext);
            DELETE
                FROM stats$database_instance i
                WHERE i.instance_number = x.instance_number
                AND i.dbid = x.dbid
                AND NOT EXISTS
                    (SELECT 1
                        FROM stats$snapshot s
                        WHERE s.dbid = i.dbid
                        AND s.instance_number = i.instance_number
                        AND s.startup_time = i.startup_time
                    );
            errcontext := 'delete "dangling" STATS$STATSPACK_PARAMETER rows';
            dbms_application_info.set_action(errcontext);
            DELETE
                FROM stats$statspack_parameter p
                WHERE p.instance_number = x.instance_number
                AND p.dbid = x.dbid
                AND NOT EXISTS
                    (SELECT 1
                        FROM stats$snapshot s
                        WHERE s.dbid = p.dbid
                        AND s.instance_number = p.instance_number
                    );
            errcontext := 'fetch/close get_snaps';
            dbms_application_info.set_action(errcontext);
        END LOOP;
        errcontext := 'restore saved settings of DBMS_APPLICATION_INFO';
        dbms_application_info.set_module(save_module, save_action);
    EXCEPTION
        WHEN OTHERS THEN
            errmsg := sqlerrm;
            dbms_application_info.set_module(save_module, save_action);
            raise_application_error(-20000, errcontext || ': ' || errmsg);
    END purge;
END sppurpkg;
/

VARIABLE jobno number;
BEGIN
    dbms_job.submit(:jobno, 'perfstat.sppurpkg.purge(7);', sysdate+(1/2), 'SYSDATE+(1/2)', TRUE);
    COMMIT;
END;
/

-- gather stats
EXECUTE DBMS_STATS.GATHER_SCHEMA_STATS(OWNNAME=>'PERFSTAT',CASCADE=>TRUE,DEGREE=>4);
--exec dbms_stats.gather_table_stats(ownname => 'perfstat', tabname => 'stats$sql_plan_usage',cascade => true,degree => 4);
--exec dbms_stats.gather_table_stats(ownname => 'perfstat', tabname => 'stats$sql_plan',cascade => true,degree => 4);
--exec dbms_stats.gather_index_stats('perfstat','STATS$SQL_PLAN_USAGE_PK');
--exec dbms_stats.gather_index_stats('perfstat','STATS$SQL_PLAN_USAGE_HV');
---------------sys
connect sys as sysdba
--prepare user and statspack parameter
select distinct(profile) from dba_profiles;
alter user perfstat profile TECHNOLOGICAL_PROFILE;
-- create sheduler for gathering snapshots
BEGIN
 DBMS_SCHEDULER.CREATE_SCHEDULE(
  schedule_name => 'perfstat.statspack_hourly',
  repeat_interval => 'FREQ=HOURLY; BYMINUTE=0');
  --repeat_interval => 'FREQ=MINUTELY;INTERVAL=15');
 DBMS_SCHEDULER.CREATE_JOB(
  job_name => 'perfstat.sp_snapshot',
  job_type => 'STORED_PROCEDURE',
  job_action => 'perfstat.statspack.snap',
  schedule_name => 'perfstat.statspack_hourly',
  comments => 'Statspack collection');
 DBMS_SCHEDULER.ENABLE('perfstat.sp_snapshot');
 END;
/

--run job
set timing on
exec dbms_scheduler.run_job('perfstat.sp_snapshot');
