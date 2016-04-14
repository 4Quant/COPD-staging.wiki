# PACS Connectivity

### Parameters

The PACS connection is defined in the class ```fourquant.pacs``` and has the following parameters

```
/**
  * The source accessible inside of spark for the pacs system
  * Created by mader on 3/31/16.
  *
  * @param debug run the tool using a test data set instead of a csv file
  * @param debug_name is the name of the patient to use in the debug mode
  * @param port which port to connect to the pacs on
  * @param server the ip address of the pacs
  * @param username the username to login with
  * @param bind the binding locally
  * @param path the path of the csv file to load with patient information
  * @param complete whether or not to autocomplete the patient information (necessary for fetching)
  */
```

### Debug Mode

A fake empty table (no connection to PACS system)

```
CREATE TEMPORARY TABLE DemoPacs
USING fourquant.pacs
OPTIONS (debug "true", debug_name "Ndsb_140");
```

### Loading with a CSV File

```
CREATE TEMPORARY TABLE CSVFedPacs
USING fourquant.pacs
OPTIONS (path "src/test/resources/simple_names.csv");
```
### Loading with a CSV File complete from PACS fetch

```
CREATE TEMPORARY TABLE CSVFedPacs
USING fourquant.pacs
OPTIONS (bind "YETI", username "OSIRIX", server "localhost", port "11112", path "src/test/resources/simple_names.csv");
```

To check to make sure the table has been loaded

```
show tables;
```

- Result

```
+-------------+--------------+--+
|  tableName  | isTemporary  |
+-------------+--------------+--+
| csvfedpacs  | true         |
+-------------+--------------+--+
```


Check the PACS system for a patient

```
SELECT lookup_patient("Ndsb_140");
```

```
+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--+
|                                                                                                                                                                                                                  _c0                                                                                                                                                                                                                   |
+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--+
| [PatientDataRow(Some(Ndsb_140),Some(140),Some(NDSB_140),None,Some(Unnamed),Some(NDSB_140),Some(sax),None,[Ljava.lang.String;@7eb0a82c,,true)]PatientDataRow(Some(Ndsb_140),Some(140),Some(NDSB_140),None,Some(Unnamed),Some(NDSB_140),Some(2ch),None,[Ljava.lang.String;@30573d2a,,true)]PatientDataRow(Some(Ndsb_140),Some(140),Some(NDSB_140),None,Some(Unnamed),Some(NDSB_140),Some(4ch),None,[Ljava.lang.String;@6bfe56c0,,true);  |
+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--+
```

Check for a patient that doesn't exist

```
SELECT lookup_patient("Thomas Re");
```

All field come back empty and we see the message ```Returned no elements, false``` at the end

```
+-------------------------------------------------------------------------------------------------------------------------------+--+
|                                                              _c0                                                              |
+-------------------------------------------------------------------------------------------------------------------------------+--+
| [PatientDataRow(Some(Thomas Re),None,None,None,None,None,None,None,[Ljava.lang.String;@6853a960,Returned no elements,false);  |
+-------------------------------------------------------------------------------------------------------------------------------+--+
```

Run a simple query against the database

```
select * from csvfedpacs;
```

```
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+-----------------------+----------+--+
| patientName  | patientID  | studyInstanceUID  | studyDate  | studyDescription  | seriesInstanceUID  | seriesDescription  | result  |                                      cmd_history                                      |        status         | success  |
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+-----------------------+----------+--+
| NDSB_142     | NULL       | NULL              | NULL       | NULL              | NULL               | NULL               | NULL    | ["RESOLVE_PATIENT_IDS"]                                                               | Returned no elements  | false    |
| Ndsb_142     | NULL       | NULL              | NULL       | NULL              | NULL               | NULL               | NULL    | ["RESOLVE_PATIENT_IDS"]                                                               | Returned no elements  | false    |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | 4ch                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | 2ch                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | sax                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | 4ch                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | 2ch                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | sax                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |                       | true     |
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+-----------------------+----------+--+
```

Run a query using a where statement

```
select * from csvfedpacs WHERE seriesDescription = "sax" AND success=true;
```

- Result

```
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+---------+----------+--+
| patientName  | patientID  | studyInstanceUID  | studyDate  | studyDescription  | seriesInstanceUID  | seriesDescription  | result  |                                      cmd_history                                      | status  | success  |
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+---------+----------+--+
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | sax                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |         | true     |
| Ndsb_140     | 140        | NDSB_140          | NULL       | Unnamed           | NDSB_140           | sax                | NULL    | ["RESOLVE_PATIENT_IDS","RESOLVE_STUDY_INSTANCE_UIDS","RESOLVE_SERIES_INSTANCE_UIDS"]  |         | true     |
+--------------+------------+-------------------+------------+-------------------+--------------------+--------------------+---------+---------------------------------------------------------------------------------------+---------+----------+--+
```

Show how many scans were not found

```
select patientName,COUNT(*) FROM csvfedpacs WHERE success=false GROUP BY patientName;
```

This shows for each patient how many missing scans from csv file

```
+--------------+------+--+
| patientName  | _c1  |
+--------------+------+--+
| NDSB_142     | 1    |
| Ndsb_142     | 1    |
+--------------+------+--+
```


## Fetching Images from PACS

Just a single patient dataset

*DEPRICATED* Use fetch_dicom_imagej 
```
SELECT fetch_dicom_file("NDSB_140","Ndsb_140");
```
(Note: in this example, StudyInstanceUID="NDSB_140", SeriesInstanceUID="Ndsb_140");

Run on multiple patients

```
SELECT fetch_dicom_file(studyInstanceUID,seriesInstanceUID) FROM csvfedpacs WHERE success=true;
```

```
+-------+--+
|  _c0  |
+-------+--+
| None  |
| None  |
| None  |
| None  |
| None  |
| None  |
+-------+--+
```

### Fetching as ImageJ Files

```
SELECT fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID) FROM csvfedpacs WHERE success=true;
```

### Run operation

```
SELECT patientName,run2(fetch_dicom_imagej(studyInstanceUID,seriesInstanceUID),"Median...","radius=3") FROM csvfedpacs WHERE success=true;
```
