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

