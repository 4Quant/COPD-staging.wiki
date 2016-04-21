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

### Loading single sequence 

```
select fetch_dicom_imagej("1.2.840.113845.11.1000000001951524609.20160229115028.6883883","1.2.840.113619.2.80.973279070.31151.1456938587.1.4.1");

```
Display details of files loaded
```
select fetch_dicom_file("1.2.840.113845.11.1000000001951524609.20160229115028.6883883","1.2.840.113619.2.80.973279070.31151.1456938587.1.4.1");
```


