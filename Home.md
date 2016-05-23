Welcome to the COPD-staging wiki!
These instructions are intended for UNIX-based operating systems (MAC/Linux) and require a minimum of command-line experience.

## Getting Started 
### 1. Basic Requirements
Ensure the following are installed on your system:
- [Git - https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Java https://www.java.com/en/download/help/download_options.xml](https://www.java.com/en/download/help/download_options.xml) 
- Ensure ```JAVA_HOME``` environment variable is set and points to your JDK installation
- [Maven https://maven.apache.org/install.html](https://maven.apache.org/install.html)

### 2. Fiji (Fiji is Just ImageJ)
Although Fiji installation is not required to call Fiji plugins from RIQAE (it contains the Fiji libraries), the FIJI plugin directory is required, and Fiji installation is recommended for testing and verification, so add the following:
- Install [Fiji](http://http://imagej.net/Fiji/Downloads)
- Set ```FIJI_HOME``` to location of Fiji (i.e. MAC: export FIJI_HOME=/Applications/Fiji.app/)

### 3. COPD-staging
Now install the COPD-staging project and create a FIJI plugin from the repository (chose your base directory and substitute "~/COPD-staging" as desired):
- Create a base directory for this project, change to this directory and clone the repository:
``` 
mkdir ~/COPD-staging;cd    ~/COPD-staging
git clone https://github.com/4Quant/COPD-staging.git
```
- Build COPD-staging:
```
cd ~/COPD-staging
mvn package
```
this will produce a number of files in the ~/COPD-staging/target/ directory and the -SNAPSHOT.jar can be used as an ImageJ/FIJI plugin.  Install it as follows:
```
cp ~/COPD-staging/target/*-SNAPSHOT.jar $FIJI_HOME/plugins/.
```
- optional: Restart Fiji and ensure that the following are listed in the "Plugins" directory:
Lung_COPD->Help Usage
Lung_COPD->Segment Lung Tissue
Lung_COPD->PD LAA Quantify SegmentedLung


### 4. Get RIQAE
- Install RIQAE - contact [4Quant.com](http://www.4quant.com) for details.
- If provided a .zip file, this can be expanded in a local subdirectory such as: ~/riqae
- Set ```RIQAE_HOME``` to this base directory.
- Create a sample tif's sub-directory filled with with your own Thorax CT images in the TIF image format ("tifs") or [download samples from here](https://github.com/4Quant/COPD-staging/tree/master/src/test/resources/mockCTs)
- Set ```SAMPLE_TIFS``` to this directory of tifs.

### 5. Launch RIQAE
- Launch RIQAE with the following command-line command. Replace ```riqae-assembly-0.1-SNAPSHOT.jar``` with the filename of your specific REQAE version as installed.
```

cd $RIQAE_HOME;java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r $SAMPLE_TIFS -d 1 -x tif --fijiDir $FUJI_HOME
```
- You should see the following (or similar) RIQAE command line in response (after 60 seconds of startup):
```
0: jdbc:hive2://127.0.0.1:8000/>
```

### 6. Perform some Simple Tests with Local Sample Images
Below are a few basic RIQAE/COPD processing test to ensure your system is installed properly. 
Commands to type follow the example ```0: jdbc:hive2://127.0.0.1:8000/>``` prompt. This prompt may vary on your system. Results to expect follow these commands and may vary slightly according to your setup.  

- Test that the default demo table has been created. 
```
0: jdbc:hive2://127.0.0.1:8000/>show tables;


+------------+--------------+--+
| tableName  | isTemporary  |
+------------+--------------+--+
| demotable  | true         |
+------------+--------------+--+
1 row selected (0.183 seconds)

0: jdbc:hive2://127.0.0.1:8000/>describe demotable;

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

0: jdbc:hive2://127.0.0.1:8000/> select name,width,height,slices from demotable;
+--------------------------------------+--------+---------+---------+--+
|                 name                 | width  | height  | slices  |
+--------------------------------------+--------+---------+---------+--+
| 00SquareLung10by10.tif               | 31     | 32      | 2       |
| 01SquareLung10k.tif                  | 221    | 155     | 2       |
| 02TwoSquare9522.tif                  | 181    | 150     | 2       |
| 03Lung3slices12658.tif               | 221    | 155     | 3       |
| 04LungBronchi13345.tif               | 221    | 155     | 3       |
| 05LungBronchiStomach14146_13345.tif  | 221    | 155     | 3       |
| 06AddOutsideAir27031_13345.tif       | 221    | 155     | 3       |
| 07AddNoise26095_13345.tif            | 221    | 155     | 3       |
| 08AddBedding36603_13345.tif          | 221    | 155     | 3       |
| 09AddSupport32464_13345.tif          | 221    | 155     | 3       |
+--------------------------------------+--------+---------+---------+--+
10 rows selected (0.359 seconds)
```
- Perform a simple Fiji built-in plugin on each image of the demotable images:
```
0: jdbc:hive2://127.0.0.1:8000/> SELECT name,runmap(image,"Measure","") AS Measure FROM demotable;
+--------------------------------------+--------------------------------------------------------------------------------------------------+--+
|                 name                 |                                             Measure                                              |
+--------------------------------------+--------------------------------------------------------------------------------------------------+--+
| 00SquareLung10by10.tif               | {"Area":[17889.079331739402],"Mean":[67.92982046416581]}                                         |
| 01SquareLung10k.tif                  | {"Area":[17889.079331739402],"Mean":[-210.55262005546635]}                                       |
| 02TwoSquare9522.tif                  | {"Area":[14178.616372988607],"Mean":[-167.5700920810313]}                                        |
| 03Lung3slices12658.tif               | {"Area":[17889.079331739402],"Mean":[67.92982046416581]}                                         |
| 04LungBronchi13345.tif               | {"Area":[17889.079331739402],"Mean":[59.53279813165961]}                                         |
| 05LungBronchiStomach14146_13345.tif  | {"Area":[17889.079331739402],"Mean":[59.53279813165961]}                                         |
| 06AddOutsideAir27031_13345.tif       | {"Area":[17889.079331739402,17889.079331739402],"Mean":[59.53279813165961,-28.788322872573346]}  |
| 07AddNoise26095_13345.tif            | {"Area":[17889.079331739402],"Mean":[-21.574660633484164]}                                       |
| 08AddBedding36603_13345.tif          | {"Area":[17889.079331739402],"Mean":[-91.04387680630565]}                                        |
| 09AddSupport32464_13345.tif          | {"Area":[17889.079331739402],"Mean":[-51.658794336593196]}                                       |
+--------------------------------------+--------------------------------------------------------------------------------------------------+--+
10 rows selected (1.196 seconds)

```
- Perform COPD-staging Plugins on demotable images:
```
0: jdbc:hive2://127.0.0.1:8000/> SELECT name,runmap(run2(image,"Segment Lung Tissue",""),"PD LAA Quantify SegmentedLung","") AS COPDQuantities FROM demotable;
+--------------------------------------+-------------------------------------------------------------------+--+
|                 name                 |    COPDQuantities                                                                                                                                                                                                           |
+--------------------------------------+-------------------------------------------------------------------+--+
| 00SquareLung10by10.tif               | {"LAA-950mm^3":[45.956472958489776],"LungVol (Liters)":[0.0],"PD15":[-1022.0]}
| 01SquareLung10k.tif                  | {"LAA-950mm^3":[0.0,3861.388193807652],"LungVol (Liters)":[0.012,0.005],"PD15":[-684.0,-1008.0]}
| 02TwoSquare9522.tif                  | {"LAA-950mm^3":[0.0],"LungVol (Liters)":[0.005],"PD15":[-684.0]}
| 03Lung3slices12658.tif               | {"LAA-950mm^3":[0.0],"LungVol (Liters)":[0.012],"PD15":[-684.0]}
| 04LungBronchi13345.tif               | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.013],"PD15":[-684.0]}
| 05LungBronchiStomach14146_13345.tif  | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.013],"PD15":[-684.0]}
| 06AddOutsideAir27031_13345.tif       | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.013],"PD15":[-684.0]}
| 07AddNoise26095_13345.tif            | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.013],"PD15":[-684.0]}
| 08AddBedding36603_13345.tif          | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.013],"PD15":[-684.0]}
| 09AddSupport32464_13345.tif          | {"LAA-950mm^3":[266.33865010033844],"LungVol (Liters)":[0.015],"PD15":[-688.0]}
+--------------------------------------+-------------------------------------------------------------------+--+
10 rows selected (1.493 seconds)

```


### Connecting to a PACS: Osirix
Now test the ability to connect to a PACS. As a first instance, we will connect to an Osirix instance running as a PACS on the same machine. 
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
