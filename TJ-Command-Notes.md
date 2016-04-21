
## Startup

```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r sampletifs/ -d 1 -x tif --fijiDir /Applications/Fiji.app/
```

Load data from PACS based on CSV file info:
```
CREATE TEMPORARY TABLE CSVFedPacs USING fourquant.pacs OPTIONS (bind "YETI", username "OSIRIX", server "localhost", port "11112", path "simple_names.csv");
```

## Example function based Queries 

```
SELECT name,mean(subtract(image,run2(image,"Median...","radius=3"))) AS Result
0: jdbc:hive2://127.0.0.1:8000/>     FROM demotable LIMIT 5;
```

```
select name,runmap(image,"Measure","") from demotable limit 5;
```

## Loading Image Sequences

### Load Single Sequence into ImageJ

This step will not typically be used in practice - mostly for testing.

```
select fetch_dicom_imagej("1.2.840.113845.11.1000000001951524609.20160229115028.6883883","1.2.840.113619.2.80.973279070.31151.1456938587.1.4.1");

```
Display details of files loaded
```
select fetch_dicom_file("1.2.840.113845.11.1000000001951524609.20160229115028.6883883","1.2.840.113619.2.80.973279070.31151.1456938587.1.4.1");
```

### Perform Plugin on All Images in a Table

Select a subset by patient name
```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from csvfedpacs  where patientname like 'Neri%';
```

Perform only on those which are fetch-able:

```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from csvfedpacs  WHERE success=true;
```
results:
```
+--------------------+--------------------------------------+------------------------------------------------------------+--+
|    patientname     |          seriesDescription           |                            _c2                             |
+--------------------+--------------------------------------+------------------------------------------------------------+--+
| Neri Mario Fasulo  | WB_3D                                | {"Area":[490000.0],"Mean":[304.36871337890625]}            |
| Neri Mario Fasulo  | Thorax Nativ 1.0 axial I50f LCAD     | {"Area":[104976.0],"Mean":[-308.26140213012695]}           |
| Neri Mario Fasulo  | Thorax Nativ 5.0 I26f 3              | {"Area":[148225.0],"Mean":[-512.7393188476562]}            |
| Neri Mario Fasulo  | Thorax Nativ 1.0 I26f 3              | {"Area":[148225.0],"Mean":[-512.4581298828125]}            |
| Neri Mario Fasulo  | Thorax Nativ 5.0 sagittal Weichteil  | {"Area":[110410.00000000087],"Mean":[-869.6973395096628]}  |
| Neri Mario Fasulo  | Localizers                           | {"Area":[262144.0],"Mean":[-189.54515838623047]}           |
+--------------------+--------------------------------------+------------------------------------------------------------+--+

```

a more complex where clause:

```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from csvfedpacs  WHERE success=true AND seriesdescription like 'WB%';
```
results
```
+--------------------+--------------------+--------------------------------------------------+--+
|    patientname     | seriesDescription  |                       _c2                        |
+--------------------+--------------------+--------------------------------------------------+--+
| Neri Mario Fasulo  | WB_3D              | {"Area":[490000.0],"Mean":[304.36871337890625]}  |
+--------------------+--------------------+--------------------------------------------------+--+

```



# Next Steps:

1. Install COPD Plugins to FIJI 
2. Test in FIJI
3. Test in RIQEA
4. Install RIQEA on PolarBear
5. Test against GEPACS ARCHIVE
6. Study SQL

