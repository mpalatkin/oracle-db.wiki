select df.bytes/1024/1024/1024 gb,df.* from dba_data_files df where lower(df.file_name) like '%u08%' and lower(df.file_name) like '%2015%' order by 1 desc nulls last;

select 'alter tablespace '|| tablespace_name||' offline normal;' from dba_data_files where tablespace_name in 
(select tablespace_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf')
union all
select '!ls -lh '||file_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf'
union all
select '!cp '||file_name||' '||file_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf'
union all
select 'alter tablespace '|| tablespace_name||' rename datafile '''||file_name||''' to '''||file_name||''';' from dba_data_files where tablespace_name in 
(select tablespace_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf')
union all
select 'alter tablespace '|| tablespace_name||' online;' from dba_data_files where tablespace_name in 
(select tablespace_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf')
/*union all
select * from dba_data_files where tablespace_name in (select tablespace_name from dba_data_files where file_name='/u00/oradata/DWH/dbf/DAGG_201701.dbf')
*/
union all
select '!>'||file_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf'
union all
select '!rm '||file_name from dba_data_files where file_name='/u08/oradata/DWH/dbf/DAGG_201701.dbf';