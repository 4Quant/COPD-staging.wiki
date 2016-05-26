To integrate a dicom header field into RIQAE calls, use the

```
fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011")


```
example with fetch_dicom_field in output
```
0: jdbc:hive2://127.0.0.1:8000/> select patientID,studydate,seriesdescription,fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0008,0060") AS MODALITY,fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011") AS SeriesNumber from fantom success=true;

+------------+------------+--------------------------------------+------------+--+
| patientID  | studydate  |          seriesdescription           | SeriesNumber  |
+------------+------------+--------------------------------------+------------+--+
| PH087      | 20160511   | Phantom_yellow 1.0 I26f 3 axial      | 5             |
| PH087      | 20160511   | Phantom_yellow 5.0 I26f 3            | 6             |
| PH087      | 20160511   | Phantom_yellow 1.0 I50F 3 LCAD (AA)  | 7             |
+------------+------------+--------------------------------------+------------+--+

```
This can be used both in the field to output and the where clause.
For example:
```
0: jdbc:hive2://127.0.0.1:8000/> select patientID,studydate,seriesdescription,fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0008,0060") AS MODALITY,fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011") AS SeriesNumber from fantom where fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011")="6" AND success=true;

+------------+------------+----------------------------+-----------+---------------+--+
| patientID  | studydate  |     seriesdescription      | MODALITY  | SeriesNumber  |
+------------+------------+----------------------------+-----------+---------------+--+
| PH087      | 20160511   | Phantom_yellow 5.0 I26f 3  | CT        | 6             |
+------------+------------+----------------------------+-----------+---------------+--+
1 row selected (5.855 seconds)
```


