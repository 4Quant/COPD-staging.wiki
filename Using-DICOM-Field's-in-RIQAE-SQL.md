To integrate a dicom header field into RIQAE calls, use the

```
fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011")
```
This can be used both in the field to output and the where clause.
For example:
```
select patientID,studydate,seriesdescription,fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011") from fantom where fetch_dicom_field(studyInstanceUID,seriesInstanceUID,"0020,0011")="6" AND success=true;
```


