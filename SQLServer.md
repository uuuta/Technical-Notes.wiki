# SQLスニペット
## テーブルの制約を取得する１
```sql
DECLARE @TABLE_NAME varchar(128);
SET @TABLE_NAME = 'テーブル名';

select 
  ST.name as TABLE_NAME
 ,SI.name as INDEX_NAME
 ,SC.name as COLMN_NAME
 ,SI.type_desc as INDEX_TYPE
 ,CASE SI.is_unique WHEN 1 THEN 'UNIQ' ELSE ' ' END as UNIQ
 ,CASE SC.is_nullable WHEN 1 THEN 'NON NULL' ELSE ' ' END as NON_NULL
 --,SI.is_unique
 --,SC.is_nullable
 --,SC.*
 --,SIC.*
FROM SYS.TABLES ST
 INNER JOIN SYS.INDEXES SI on ST.object_id=SI.object_id
 INNER JOIN SYS.INDEX_COLUMNS SIC on SI.object_id=SIC.object_id AND SI.index_id=SIC.index_id
 INNER JOIN SYS.COLUMNS SC on SC.object_id=SI.object_id AND SC.column_id=SIC.column_id
WHERE ST.name = @TABLE_NAME
```

## テーブルの制約を取得する２
```sql
use 【ここでDB指定】;
select e.name AS 'テーブル名'
      ,a.name AS 'カラム名'
      ,case when d.name is not null
            then '○'
            else null
            end as '主キー'
      ,case when a.is_nullable = 0
            then '有'
            else NULL
            end as NULL制約
      ,b.name as 'データ型'
      ,a.max_length as '長さ'
      ,case when c.index_column_id is not null
            then '○'
            else null
            end as 'INDEX'
from sys.columns as a LEFT OUTER JOIN sys.types as b
                      ON a.system_type_id = b.system_type_id
                      and b.schema_id = '4'
                      
                      LEFT OUTER JOIN sys.index_columns as c
                      ON a.object_id = c.object_id
                      and a.column_id = c.column_id

                      LEFT OUTER JOIN sys.key_constraints as d
                      ON a.object_id = d.parent_object_id
                      and a.column_id = c.column_id
     ,sys.tables as e
     where a.object_id = e.object_id
     order by e.name,a.column_id,c.index_column_id
```
