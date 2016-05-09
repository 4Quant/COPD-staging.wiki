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
| Killamanjari Heinz          | true     | USB00012312356  | Ct Thorax-Abdomen-Becken  | Monitoring 10.0 B30s           |
|
| Zinfindel Peter          | true     | USB0003131238461  | Ct Thorax                 | Monitoring 10.0 B31f           |
| Zippy Peter          | true     | USB00012312773  | Ct Thorax -Hals           | Thorax 3.0 I31f 3              |
+------------------------+----------+----------------+---------------------------+--------------------------------+--+
34 rows selected (2.604 seconds)

```


### Perform a simple Plugin on all Stolz45

```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from Stolz45  WHERE success=true;

```

### Perform Lung Segmentation and Quantization on all Stolz45
```

select patientID,studydate,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"PD LAA Quantify SegmentedLung","") from Stolz45 where success=true;
```

Example of NSLICES
```
select patientname,patientID,studydate,seriesDescription,nslices(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID)) AS sliceNums from Stolz3id  WHERE success=true AND seriesdescription like 'Thorax%I26f%' AND nslices(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID))>310;
```

Example of Lung Segmentation and Quantification
```
select patientID,studydate,seriesdescription,runmap(run2(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Segment Lung Tissue",""),"PD LAA Quantify SegmentedLung","") from Stolz3id where success=true;

```
