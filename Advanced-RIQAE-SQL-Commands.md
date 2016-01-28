## Creating new Tables

```sql
CREATE EXTERNAL TABLE parquet_test (name string) STORED AS PARQUET LOCATION '/Users/mader/Desktop/testdb';
```


CREATE EXTERNAL TABLE output_test as (SELECT sample from demotable) STORED AS PARQUET LOCATION '/Users/mader/Desktop/outputdb';
```