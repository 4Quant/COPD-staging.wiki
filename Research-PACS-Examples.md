## Research PACS Coords

```
Server
GRASP_SERVER@10.5.66.120:4100 

Caller
AET: YETI@10.40.38.52:11113

```

## Example FindScu

```
findscu   -r PatientID -r StudyDate -r StudyDescription -r StudyInstanceUID  -c GRASP_SERVER@10.5.66.120:4100   -m 00080052="STUDY"  -b YETI -m PatientID=USB0003510658
```

## Example RIQAE


Sample CSV:
```
Patient Name;Patient ID;Study Instance UID;Study Date;Study Description;Series Instance UID;Series Description;Result
JOE^SMOE;;;;;;;
ROSSI^MARIO;;;;;;;
;USB0003510658;;;;;;
```

Start RIQAE:
```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r sampletifs/ -d 1 -x tif --fijiDir /Applications/Fiji.app/
```

Create Table:
```
CREATE TEMPORARY TABLE Stolz3 USING fourquant.pacs OPTIONS (bind "YETI", username "GRASP_SERVER", server "10.5.66.120", port "4100", path "stolz3grasp.csv");
```

