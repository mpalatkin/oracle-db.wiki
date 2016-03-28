http://www.online-database.eu/index.php/performance-tuning/179-sql-tuning-advisor-using-the-command-line
http://oracledba.blogspot.com/2009/11/sql-tuning-advisor-commands.html

--Creating tuning task
DECLARE
l_sql VARCHAR2(3200);
l_sql_tune_task_id VARCHAR2(100);
BEGIN
l_sql := 'SELECT COUNT (*) FROM MY_TABLE';

l_sql_tune_task_id := DBMS_SQLTUNE.create_tuning_task (
sql_text => l_sql,
scope => DBMS_SQLTUNE.scope_comprehensive,
time_limit => 360,
task_name => 'Yossi_Nixon_tuning_task1',
description => 'Tuning task for sql');
DBMS_OUTPUT.put_line('l_sql_tune_task_id: ' || l_sql_tune_task_id);
END;
/

--Running the tuning task
EXEC DBMS_SQLTUNE.execute_tuning_task(task_name => 'Yossi_Nixon_tuning_task1');

--Tracking after the tuning task
SELECT * FROM dba_advisor_log
WHERE task_name ='Yossi_Nixon_tuning_task1';

--Checking the recommendations of the advisor after the task is completed;
SET LONG 10000;
SET PAGESIZE 1000
SET LINESIZE 200
SELECT DBMS_SQLTUNE.report_tuning_task('Yossi_Nixon_tuning_task1') AS recommendations FROM dual;

--hen You done, you can delete the task
BEGIN
DBMS_SQLTUNE.drop_tuning_task (task_name => 'Yossi_Nixon_tuning_task1');
END;
/
******************************************************************************************************************
set serveroutput on;
set long 20000;
set linesize 200;

DECLARE
l_sql               VARCHAR2(3000);
l_sql_tune_task_id  VARCHAR2(100);
BEGIN
l_sql := q'!SELECT distinct x,y,z FROM 
owner.T1 A, 
owner.T2 B  
WHERE 
B.ID = A.ID AND 
AND NOT EXISTS (SELECT 'x' FROM OWNER.T2 WHERE STATUS = 'LOADED' AND ID3 = A.ID4)!'; -- This is the statement we would like to tune
l_sql_tune_task_id := DBMS_SQLTUNE.create_tuning_task (
sql_text    => l_sql,
user_name   => 'OWNER',
scope       => DBMS_SQLTUNE.scope_comprehensive,
task_name   => 'OWNER_TUNING_TASK_01',
description => 'TUNING TASK FOR OWNER WITH SELECT DISTINCT');
DBMS_OUTPUT.put_line('l_sql_tune_task_id: ' || l_sql_tune_task_id);
END;
/

begin
DBMS_SQLTUNE.execute_tuning_task(task_name => 'OWNER_TUNING_TASK_01');
end;
/

--PL/SQL procedure successfully completed.



select task_name,status from dba_advisor_log where task_name like 'OWNER%';

TASK_NAME                      STATUS
------------------------------ -----------
OWNER_TUNING_TASK_01           COMPLETED

SELECT DBMS_SQLTUNE.report_tuning_task('OWNER_TUNING_TASK_01') AS recommendations FROM dual;

execute dbms_sqltune.accept_sql_profile(task_name => 'OWNER_TUNING_TASK_01', replace => TRUE);  

--How to accept a SQL profile

DECLARE
l_sql_tune_task_id  VARCHAR2(100);
BEGIN
l_sql_tune_task_id := DBMS_SQLTUNE.accept_sql_profile (
task_name => 'OWNER_TUNING_TASK_01',
name      => 'OWNER_TUNING_TASK_01');
DBMS_OUTPUT.put_line('l_sql_tune_task_id: ' || l_sql_tune_task_id);
END;
/

--PL/SQL procedure successfully completed.