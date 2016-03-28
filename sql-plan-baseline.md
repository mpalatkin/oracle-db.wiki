Как применить baseline для запроса на основе другого запроса
У нас есть запрос с неэффективным планом выполнения. Менять этот запрос нельзя. В тако случае можно на основе этого запроса поострить аналогичный запрос, например применив хинты или поменяв параметры БД, влияющие на построение плана запроса. Затем создается baseline для этого нового запроса и применяется для оригинального запроса.
Например у нас есть запрос
select name from v$database;
sql_id = yyyyyyyyyyyy
План запроса
full table scan

Нам необходимо использование индекса. Создаем запрос на основе оригинала с хинтом
select /*+ index(n)*/ name from v$database n;
sql_id = xxxxxxxxxxxx
План запроса
index scan
Выполняем запрос для того, чтобы его план попал в кэш

После этого применяем baseline этого запроса к оригинальному запросу:

declare
l_sql long;
cnt number;
begin
select sql_text into l_sql from DBA_HIST_SQLTEXT where sql_id=’xxxxxxxxxxxx’;
cnt:=DBMS_SPM.LOAD_PLANS_FROM_CURSOR_CACHE(sql_id => ‘yyyyyyyyyyyy’,plan_hash_value=>2966584431,fixed=>’YES’,sql_text=>l_sql);
end;

plan_hash_value можно найти в мониторинге или в v$sql

Выполняем оригинальный запрос
select name from v$database;
План запроса
index scan
