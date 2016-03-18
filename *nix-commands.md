--drop first n rows
sed -e '1,nd' test.txt >test1.txt | mv test1.txt test.txt

--drop files older then n days
find /u00/oracle/product/11.2.0.3/rdbms/audit/* -mtime +n -exec rm {} \;

--count lines in text files
wc -l textfile.txt

--make archive
tar cvfz test.tar.gz test/

-- delete, compress huge amount of files
for i in *; do
find /u00/oracle/AWR/20160204_awr_cisclem/8-days/$i -mtime +1 -exec rm -f {} \;
done


for i in *; do
find /u00/oracle/AWR/20160204_awr_cisclem/1/$i -mtime +1 -exec gzip {} \;
done

for i in *; do
bzip2 -9 /u02/app/oracle/admin/ARCHUPS/audit/$i
done

--find text
find /path/to/parent -type f -exec grep 'XXX' /dev/null {} +

mv /u01/app/oracle/product/11.2.0.2/rdbms/audit /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160210 && mkdir /u01/app/oracle/product/11.2.0.2/rdbms/audit && tar -cf /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160210.tar /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160210 && rm -Rf /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160114 && bzip2 -9 /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160210.tar


-- gzip command
gzip -c file1 file2 > trace_20150805.gz
tar cf - foo | gzip -c > foo.tar.gz

sed -e '1,1598000d' metric_collection.txt >metric_collection1.txt | mv metric_collection1.txt metric_collection.txt


prstat -a -s rss


echo date
date
echo ----------------------------------------------------------------
echo prstat rss
prstat -a -s rss 1 2
echo ----------------------------------------------------------------
echo vmstat
vmstat 2 10
echo ----------------------------------------------------------------
echo iostat
iostat -xtc 2 3
echo ----------------------------------------------------------------
echo prstat ml
prstat -mL 1 3
echo ----------------------------------------------------------------
echo sar
sar -u
echo ----------------------------------------------------------------

sar -f //var/adm/sa/sa...

query session /server:SERVER2
tsdiscon SessionId /server:SERVER2 /v
mstsc /v:server /admin
qwinsta /server:172.28.193.146
rwinsta id сессии /server:172.28.193.146