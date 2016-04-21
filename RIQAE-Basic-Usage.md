# Radiology database-service built on top of IQAE

# User

The program can be executed by running the fourquant.riqae.demo class. Since there are many dependencies, I suggest downloading the complete.tar from the downloads section. 
To run simply execute the following command from within the zip file

```java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -?```

- To change the root path for finding images use the ```--rootdir``` argument
- To change the depth of search ```--rootdepth``` (number of */ added to the query)
- To change the filetype use ```--filext```
- To change the Fiji Root Directory use ```--fijidir```

This creates a new RIQAE instance as well as a connection to it. An example command that works from the home directory is 
```
java -cp assembly/libs/datanucleus-api-jdo-3.2.6.jar:assembly/libs/datanucleus-core-3.2.10.jar:assembly/libs/datanucleus-rdbms-3.2.9.jar:assembly/target/riqae-assembly-0.1-SNAPSHOT.jar fourquant.riqae.demo -r documents/ -d 1 -x tif
```


The Spark-backend can be viewed by browsing to ```http://localhost:4040```. Commands can then be
  execute by typing commands in the command-line interface. For example ```show tables;``` to
  show the names of tables. 

```
+------------+--------------+
| tableName  | isTemporary  |
+------------+--------------+
| demotable  | true         |
+------------+--------------+
```

To see the layout of the table type ```describe demotable;```

```
+-----------+-----------------------+----------+
| col_name  |       data_type       | comment  |
+-----------+-----------------------+----------+
| path      | string                |          |
| name      | string                |          |
| parent    | string                |          |
| fullpath  | array<string>         |          |
| width     | int                   |          |
| height    | int                   |          |
| image     | PortiableImagePlus[]  |          |
+-----------+-----------------------+----------+
```

For basic operations showing full SQL support try
```sql
SELECT width,avg(height),count(*) FROM demotable GROUP BY width;
```

with results like 

```
+--------+---------+------+
| width  |   _c1   | _c2  |
+--------+---------+------+
| 640    | 480.0   | 1    |
| 878    | 821.0   | 1    |
| 1280   | 1024.0  | 4    |
| 894    | 640.0   | 1    |
+--------+---------+------+
```

For more fun IQAE-like operations try typing

```sql
SELECT fullpath,mean(subtract(image,run2(image,"Median...","radius=3")))
    FROM demotable LIMIT 5;
```

```
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
|                                                                            fullpath                                                                             |          _c1          |
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
| ["file:","Users","mader","Downloads","facebook-kevinmader902","photos","513381606990","526662042890.jpg"]                                                       | 0.20524319108811018   |
| ["file:","Users","mader","Downloads","facebook-kevinmader902","photos","513381611980","526662117740.jpg"]                                                       | -0.10704939841819804  |
| ["file:","Users","mader","Downloads","facebook-kevinmader902","photos","926750442530","647496354960.jpg"]                                                       | -0.6054181562445057   |
| ["file:","Users","mader","Downloads","keynote_mockup_templates_for_keynote_and_powerpoint","Keynote Files","Android 3 Library Mockup.key","preview-micro.jpg"]  | -0.289002557544757    |
| ["file:","Users","mader","Downloads","keynote_mockup_templates_for_keynote_and_powerpoint","Keynote Files","Windows 7 Mockup.key","preview.jpg"]                | -0.17663454365839398  |
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------+-----------------------+
5 rows selected (1.073 seconds)
```

To show the full functionality, including join and group operations try

```sql
SELECT ABS(AVG(mean(subtract(f1.image,run2(f2.image,"Median...","radius=3")))))
  FROM demotable f1 JOIN demotable f2
  ON f1.name=f2.name GROUP BY f1.parent;
```

For an answer showing the difference between images after running a median filter

```
+----------------------+
|         _c0          |
+----------------------+
| 0.08834437549515303  |
+----------------------+
```

## Creating Tables
The ability to create new tables from arbitrary sources / directories has now been enabled from
within Beeline / JDBC. The basic idea is to utilize the ```CREATE TABLE``` command.

An easy example with synthetic data is:

```sql
CREATE TEMPORARY TABLE debugImages
USING ch.fourquant.images.debug
OPTIONS (path "Synthetic", count "10");
```

With an empty result

```
+---------+
| Result  |
+---------+
+---------+
```

But the new table can be seen with ```SHOW TABLES;```

```
+--------------+--------------+
|  tableName   | isTemporary  |
+--------------+--------------+
| debugimages  | true         |
| demotable    | true         |
+--------------+--------------+
```

And the number of rows can be verified by using the ```SELECT count(*) FROM debugimages```

```
+------+
| _c0  |
+------+
| 10   |
+------+
```

### IO-Based Tables

In addition real tables can be generated using existing image file-systems

```sql
CREATE TEMPORARY TABLE HikingImages
USING ch.fourquant.images
OPTIONS (path "/Users/mader/Dropbox/Personal/*/*.jpg");
```

### Remote Tables

Or remote file-systems (like HDFS or Amazon S3)

```sql
CREATE TEMPORARY TABLE BoneImages
USING ch.fourquant.images
OPTIONS (path "s3n://4quant-demo/Bone-Study/*/*.tiff");
```


### CSV Tables
Tables can also be created from CSV files using our adapted
[spark-csv](https://github.com/4Quant/spark-csv) package (soon to be
integrated into the standard package).

For the following text file (myfile.csv)
```
Name,Age,Height
Bob,10,180
Joe,20,200
Tom,30,10
```

We can read it into a new table using the following command

```sql
CREATE TEMPORARY TABLE SimpleCSV
USING com.databricks.spark.csv
OPTIONS (path "~/Dropbox/myfile.file", header "true", inferSchema "true")
```

And analyze it using standard SQL commands and join it to other tables (including image tables)


For example:

```
SELECT imtable.sample 
FROM stolz45 imtable, simplecsv pttable 
WHERE imtable.sample == pttable.filename 
      AND include == "true";
```



# Search Engines / Comparing Images
Limited functionality has been built into the demo for comparing/searching images. The basic
approach for comparing images is comparing their histograms. Histograms can be produced with the
```HIST(image)``` or ```HIST3(image,min,max,bins)``` methods.

```
SELECT f1.name,hist3(f1.image,0.0,1000.0,10)
FROM FamilyImages f1 LIMIT 1
```

Producing a result of:

```
[is_00008.jpg,[ArrayBuffer(0.0, 111.11111111111111, 222.22222222222223, 333.33333333333337, 444.44444444444446, 555.5555555555555, 666.6666666666667, 777.7777777777778, 888.8888888888889, 1000.0),ArrayBuffer(2, 0, 0, 0, 0, 2, 0, 4, 0, 0)]]
```

## Caching
To avoid recalculating results caches of tables can be made using the ```CACHE``` command.

```sql
CACHE [LAZY] TABLE [AS SELECT] ...
```


## Comparing

To compare image, there is the ```HIST_COMPARE``` function which takes two images as arguments
and produces a distance based on the histograms between 0 and 1. The following code compares each
 images to every other image and returns all of the images which are closer than 0.5 apart.

```
SELECT nm1,nm2,score FROM (
        SELECT f1.name nm1,f2.name nm2,hist_compare(f1.image,f2.image) score
        FROM FamilyImages f1, FamilyImages f2 WHERE f1.name != f2.name
    ) score_table
ORDER BY score
```

Results in:

```
[is_00051.jpg,is_00076.jpg,0.1516281809035361]
[is_00076.jpg,is_00051.jpg,0.1516281809035361]
[is_00076.jpg,is_00048.jpg,0.2077993557773829]
[is_00048.jpg,is_00076.jpg,0.2077993557773829]
[is_00051.jpg,is_00048.jpg,0.2433341250201114]
[is_00048.jpg,is_00051.jpg,0.2433341250201114]

```

# Non-image Commands

- ```runrow(image, macro_command, macro_options)``` -  Run a function on an image and return the first row of the results table as a map
- ```runmap(image, macro_command, macro_options)``` -  Run a function on an image and return the first row of the results table as a map

# Developer
## Usage

Add the dependency to your SBT project by adding the following to `build.sbt`:

```scala
resolvers += "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"

libraryDependencies += "fourquant" %% "fourquant-db" % "0.1-SNAPSHOT"
```

The demo can be used by running the tests



## Beeline

```
!connect jdbc:hive2://127.0.0.1:8000/
show tables;
SELECT name,stats(image) FROM demotable
```


## ODBC Setup in Excel
### iODBC

First setup iODBC from here: http://www.iodbc.org/dataspace/iodbc/wiki/iODBC/Downloads

### Simba Spark SQL Connector
http://www.simba.com/connectors/apache-spark-driver#documentation_content

### Hive ODBC Driver (Crashes)

First get the HDP 2.2 version of the Hive ODBC Plugin from [here](http://hortonworks
.com/products/releases/hdp-2-2/#add_ons). The download can then be completed by following the
[link](http://hortonworks.com/products/releases/hdp-2-2/#)

User Guide - http://hortonworks.com/wp-content/uploads/2014/05/Product-Guide-HDP-2.1-v1.01.pdf

```
Hive ODBC Driver for HDP 2.2 (v2.0)
The Hortonworks Hive ODBC Driver allows you to connect popular Business Intelligence (BI) tools to query, analyze and visualize data stored within the Hortonworks Data Platform. The 2.0 driver supports new HDP 2.2 features including Temporary Tables, Transactions with ACID guarantees and multiple HiveServer2 instances in High Availability configuration via Zookeeper.
```


