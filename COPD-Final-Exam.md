# COPD FINAL EXAM: Commands for System Test

## TEST 01
### Prepare Patient Name files
Ensure that the following files are in the riqae directory:

```
yeti:riqae tomjre$ cp /Users/tomjre/./Desktop/tomjre_gmailcom/USBshare/COPDfinalTestData/*.csv .
yeti:riqae tomjre$ ls *.csv
Stolz200Plus_PatientList.csv	Stolz45_PatientList.csv		simple_names.csv

```

### Launch RIQAE
```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r sampletifs/ -d 1 -x tif --fijiDir /Applications/Fiji.app/
```

### Load Stolz45 Data Table
```
CREATE TEMPORARY TABLE Stolz45 USING fourquant.pacs OPTIONS (bind "YETI", username "OSIRIX", server "localhost", port "11112", path "Stolz45_PatientList.csv");
```

### Check Results

```
select patientName,success,patientID,studyDescription,seriesDescription from STOLZ45 where success=true;

+------------------------+----------+----------------+---------------------------+--------------------------------+--+
|      patientName       | success  |   patientID    |     studyDescription      |       seriesDescription        |
+------------------------+----------+----------------+---------------------------+--------------------------------+--+
| Kilcher Heinz          | true     | USB0003110656  | Ct Thorax-Abdomen-Becken  | Monitoring 10.0 B30s           |
|
| Ziegler Peter          | true     | USB0003138461  | Ct Thorax                 | Monitoring 10.0 B31f           |
| Ziegler Peter          | true     | USB0002387773  | Ct Thorax -Hals           | Thorax 3.0 I31f 3              |
+------------------------+----------+----------------+---------------------------+--------------------------------+--+
34 rows selected (2.604 seconds)

```


### Perform a simple Plugin on all Stolz45

```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from Stolz45  WHERE success=true;

```

