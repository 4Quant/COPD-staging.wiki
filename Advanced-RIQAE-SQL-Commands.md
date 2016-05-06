## Creating new Tables
### Temporary Tables

From a subset of results (valid entries in the database)

```sql
CREATE TEMPORARY TABLE valid_patients (name string, studyID string, seriesID string);
INSERT OVERWRITE TABLE valid_patients select patientName,studyInstanceUID,seriesInstanceUID from DemoPacs where success=true;
```

```sql
CREATE TEMPORARY TABLE valid_patients_images (patient string, imagedata binary); //TODO not quite working yet
INSERT OVERWRITE TABLE ct_images select patientName,fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID) from DemoPacs where success=true;
```

### External
```sql
CREATE EXTERNAL TABLE parquet_test (name string) STORED AS PARQUET LOCATION '/Users/mader/Desktop/testdb';
```

```sql
CREATE EXTERNAL TABLE output_test as (SELECT sample from demotable) STORED AS PARQUET LOCATION '/Users/mader/Desktop/outputdb';
```



## Exploding Tables (Useful for Map-fields)

```sql
SELECT explode(myMap) AS (myMapKey, myMapValue) FROM myMapTable;
```

### Real Example
```sql
select explode(str_to_map("lungvol=5,age=10",",","=")) as (mmk,mmv);
```

- _Result_

```bash
+----------+------+--+
|   mmk    | mmv  |
+----------+------+--+
| lungvol  | 5    |
| age      | 10   |
+----------+------+--+
```

## Lateral Views

```sql
SELECT pageid, adid
FROM pageAds LATERAL VIEW explode(adid_list) adTable AS adid;
```

### Real Example 
Using Demo Table

```sql
select name, pathEle from demotable lateral view explode(fullpath) pTab as pathEle;
```

- _result_

```bash
+--------------+--------------+--+
|     name     |     ele      |
+--------------+--------------+--+
| flt_img.tif  | file:        |
| flt_img.tif  | Users        |
| flt_img.tif  | mader        |
| flt_img.tif  | Dropbox      |
| flt_img.tif  | 4Quant       |
| flt_img.tif  | Projects     |
| flt_img.tif  | usb-riqae    |
| flt_img.tif  | documents    |
| flt_img.tif  | flt_img.tif  |
+--------------+--------------+--+
```

See more examples [here](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+LateralView)

## Help Inside of Hive

### List functions

```sql
show functions "run.*"
```

### Get help for functions
```sql
describe function str_to_map;
```