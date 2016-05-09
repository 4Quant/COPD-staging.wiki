Welcome to the COPD-staging wiki!

## Getting Started 
- Install [Fiji](http://http://imagej.net/Fiji/Downloads) and note location of base directory (on MAC, this is typically: /Applications/Fiji.app/)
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
- Setup OSIRIX PACS 


- Create PatientList CSV input file
- Query to Complete PatientList
- Perform Simple Quantization on PatientList
- Perform COPD PD15/LAA Quantization
