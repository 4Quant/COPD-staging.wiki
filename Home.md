Welcome to the COPD-staging wiki!

## Getting Started 
- Install [Fiji](http://http://imagej.net/Fiji/Downloads) and note location of base directory (on MAC, this is typically: /Applications/Fiji.app/)
- Download this repository to your local machine. Ensure that you have maven installed. From the principle directory of your machine you need to have maven installed on your machine and you simply run 
```
mvn package
```

which will produce a number of files in the ```target/``` directory. The ```-SNAPSHOT.jar```
can be used as an ImageJ/FIJI plugin.
- Install RIQAE
- Create a subdirectory of home directory of RIQAE called "sampletifs" and copy some sample tifs to this subdirectory directory. [For same samples, click here sample - tifs](https://github.com/4Quant/COPD-staging/tree/master/src/test/resources/mockCTs)
- Launch RIQAE - change to the base directory of RIQAE (.../riqae/): 
(replace FIJI home directory as needed)
```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r sampletifs/ -d 1 -x tif --fijiDir /Applications/Fiji.app/
```
- Simple Tests:
Test that the default demo table has been created. 
Try:
```
show tables;
```
Should result in:
```
+------------+--------------+--+
| tableName  | isTemporary  |
+------------+--------------+--+
| demotable  | true         |
+------------+--------------+--+
1 row selected (0.183 seconds)
```
try 
```
describe demotable;
```
Should result in:
```
+-----------+-----------------------+----------+--+
| col_name  |       data_type       | comment  |
+-----------+-----------------------+----------+--+
| path      | string                |          |
| name      | string                |          |
| parent    | string                |          |
| fullpath  | array<string>         |          |
| width     | int                   |          |
| height    | int                   |          |
| slices    | int                   |          |
| image     | PortableImagePlusSQL  |          |
+-----------+-----------------------+----------+--+
8 rows selected (0.055 seconds)

```
## PACS based COPD
- [Setup Osirix as a PACS](https://github.com/4Quant/COPD-staging/wiki/How-To-Setup-Osirix-PACS)  
- Load Patient Data to Osirix PACS 
- Create PatientList CSV input file.  As a demo, create a sample PatientList file containing a list of PatientNames taken from your Osirix PACS.  Include any available fields of the following:
```
PatientName;PatientID;StudyInstanceUID;StudyDate;StudyDescription;SeriesInstanceUID;SeriesDescription;Result
```

So for three made up subjects, with some names and some patientID available, a typical file will be:
```
yeti:riqae tomjre$ cat studyData3.csv 
Patient Name;Patient ID;Study Instance UID;Study Date;Study Description;Series Instance UID;SeriesDescription Description;Result
Neri^Mario;;;;;;;
Rossi Maria;;;;;;;
Verdi Simona;;;;;;;

```
- Load Table based on this CSV file:
```
CREATE TEMPORARY TABLE studyData3 USING fourquant.pacs OPTIONS (bind "YETI", username "OSIRIX", server "localhost", port "11112", path "studyData3.csv");
```

- Query to Complete PatientList
```
select patientname,patientid,studydate,studydescription,success from studyData3;
```
- Perform Simple Quantization on PatientList
```
select patientname,seriesDescription,runmap(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Measure","") from csvfedpacs  WHERE success=true;
```

- Perform COPD PD15/LAA Quantization:

```
select patientname,seriesDescription,studydate,runmap(run2(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Segment Lung Tissue",""),"PD LAA Quantify SegmentedLung","") from studyData3 where success=true limit 5;
```




