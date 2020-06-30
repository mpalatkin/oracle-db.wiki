-- xargs link
https://blog.selectel.ru/xargs-mnogoobrazie-priyomov-ispolzovaniya/

--gzip files in current dir
ls | xargs -l gzip
find . -name "*.pl" | xargs tar -cf pl.tar

--move files older then 1 day
find /u00/oracle/diag/rdbms/dwh/DWH/trace -mtime +1 -type f | xargs -I '{}' mv '{}' bkp20171122/

--drop first n rows
sed -e '1,nd' test.txt >test1.txt | mv test1.txt test.txt

--drop files older then n days
find /u00/oracle/product/11.2.0.3/rdbms/audit/* -mtime +1 -exec rm {} \;

--count lines in text files
wc -l textfile.txt

-- cpunt files in dir
find . -name "name" | wc -l


--make archive
tar cvfz test.tar.gz test/

-- delete, compress huge amount of files
for i in *; do
find /u00/oracle/diag/rdbms/dwh/DWH/trace/$i -mtime +1 -exec rm -f {} \;
done

find /opt/bc/admin/diag/rdbms/karkaz/KARKAZ/trace/* -mtime -7 -exec cp {} /opt/bc/admin/diag/rdbms/karkaz/KARKAZ/trace/dwhread_trace/ \;

find /opt/bc/admin/diag/rdbms/karkaz/KARKAZ/trace/* -mtime -7 -print|xargs tar -rf archive.tar

for i in *; do
find /u00/oracle/AWR/20160204_awr_cisclem/1/$i -mtime +1 -exec gzip {} \;
done

for i in *; do
bzip2 -9 /oracle/product/11.2.0.3/rdbms/audit/$i
done

--find text
find /path/to/parent -type f -exec grep 'XXX' /dev/null {} +

mv /oracle/product/11.2.0.3/rdbms/audit /oracle/product/11.2.0.3/rdbms/audit_archive_20160801 && mkdir /oracle/product/11.2.0.3/rdbms/audit && tar -cf /oracle/product/11.2.0.3/rdbms/audit_archive_20160801 /oracle/product/11.2.0.3/rdbms/audit_archive_20160801 && rm -Rf /oracle/product/11.2.0.3/rdbms/audit_archive_20160801 && bzip2 -9 /u01/app/oracle/product/11.2.0.2/rdbms/audit_archive_20160210.tar

list files in the order of file size 
ls -l|sort -nk5 
-n: numeric 
-k5: key field definition(sort by the 5th field)



-- swap
ps -eo vsz,rss,pid,args | sort -n

swap -s

cd /proc
for i in *; do
    SWAP=`pmap -S $i | grep ^total | awk '{ print $3; }'`
    [ "xx$SWAP" != "xx" ] && echo "$SWAP bytes $i"
done | sort -n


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

sar -f /var/adm/sa/sa... - unix
sar -f /var/log/sa/sa... - linux

query session /server:10.1.0.115
tsdiscon SessionId /server:SERVER2 /v
mstsc /v:172.28.84.103 /admin
qwinsta /server:172.28.193.146
rwinsta id сессии /server:172.28.193.146


for i in *.aud.gz; do
mv /u00/oracle/product/11.2.0.3/rdbms/audit/$i /u00/oracle/product/11.2.0.3/rdbms/audit/20160811_bkp
done

for f in *.aud.gz; do mv "$f" ; done

find /usr/lib/bc/onlrep -type f | xargs grep -li "create_rep_scripts.log"

--nohup script	
nohup bash -c "sqlplus  -s / as sysdba @gather_tb_sts.sql" &

find . -name "*.aud" -print|xargs tar -rf archive.tar && find . -name "GEO*" -print|xargs rm

find . -name '*.gz' -type f | xargs -I '{}' mv {} bkp_20170808/

#! /usr/bin/ksh 
# list last 5 archive log file names 
${ORACLE_HOME}/bin/sqlplus "/ as sysdba" <<EOF 
spool something 
select * from v\$loghist 
where rownum < 5 ; 
spool off; 
exit 
EOF 


-- grant
icacls "C:\FileMap" /grant vimpelcom_main\MPalatkin:(OI)(CI)F /T
-- sim link list
dir /AL /S C:\
-- robocopy
robocopy "\\10.50.255.49\C$\Users\MPalatkin\Documents\stage.beeline.am.rar" "D:\Sites\stage.beeline.am.rar" /E /XF 500-100.asp 

robocopy \\10.50.255.44\d$\Files D:\Files /E /XD static.beeline.kg static.beeline.uz static.beeline.tj

robocopy \\10.50.255.44\d$\Sites D:\Sites /E /XD api.eshop.beeline.kg api.eshop.beeline.tj api.eshop.beeline.uz qa.beeline.kg.live qa.beeline.kg.shopapi.live qa.beeline.kg.stage qa.beeline.tj.live qa.beeline.tj.shopapi.live qa.beeline.tj.stage qa.beeline.uz.live qa.beeline.uz.shopapi.live qa.oms.beeline.kg qa.oms.beeline.uz qa.oms.beeline.tj

-- memory sun os
prtconf | grep Memory

--auto zip
"%ProgramFiles%\WinRAR\WinRAR.exe" m -agYYYY-MM-DD -cfg- -ep1 -ibck -m5 -r -to30d -y "D:\Logs\archive\ARCHIVEW3SVC1_.zip" "D:\Logs\W3SVC1"




#To insert a new line after every 9 rows, go to Search > Replace menu (shortcut CTRL+H) and do the following:

Find what:
(.*\r?\n){9}\K
Replace:
Your new line\n
Select radio button "Regular Expression"
Then press Replace All


[‎06/‎11/‎18 9  : 56]  Bolgov Denis:  
tail -f iostat.root.20181106_09_00_02.log |egrep -v "c1t|c2t|rmt|c0" 
more iostat.root.20181102_17_00_00.log |egrep -v "c1t|c2t|rmt|c0"|more 
 
[‎06/‎11/‎18 9  : 58]  Bolgov Denis:  
/export/home/stat/log  
 
iostat -zxcnC 20


-- check port availibility
if timeout 5 bash -c '</dev/tcp/kz-ocm01.kar-tel.local/4460 &>/dev/null'
then
  echo "Port is open"
else
  echo "Port is closed"
fi