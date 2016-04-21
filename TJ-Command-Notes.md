## ... page under construction.

### Startup

```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r sampletifs/ -d 1 -x tif --fijiDir /Applications/Fiji.app/
```

Load data from PACS based on CSV file info:
```
CREATE TEMPORARY TABLE CSVFedPacs2 USING fourquant.pacs OPTIONS (bind "YETI", username "OSIRIX", server "localhost", port "11112", path "simple_names.csv");
```

### Some random examples of queries... 

```
SELECT name,mean(subtract(image,run2(image,"Median...","radius=3"))) AS Result
0: jdbc:hive2://127.0.0.1:8000/>     FROM demotable LIMIT 5;
```

```
select name,runmap(image,"Measure","") from demotable limit 5;
```