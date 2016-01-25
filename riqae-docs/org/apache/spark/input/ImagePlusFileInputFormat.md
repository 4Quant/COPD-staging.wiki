
#               org.apache.spark.input.ImagePlusFileInputFormat               #

```scala
class ImagePlusFileInputFormat extends StreamFileInputFormat[PortableImagePlus]
```

The new (Hadoop 2.0) InputFormat for imagej files (not be to be confused with
the recordreader itself)


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ImagePlusFileInputFormat()`                                         ###


--------------------------------------------------------------------------------
                                 Value Members
--------------------------------------------------------------------------------


### `final def !=(arg0: Any): Boolean`                                       ###

* Definition Classes
  * Any


### `final def !=(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def ##(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def ==(arg0: Any): Boolean`                                       ###

* Definition Classes
  * Any


### `final def ==(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def addInputPathRecursively(arg0: List[FileStatus], arg1: FileSystem, arg2: Path, arg3: PathFilter): Unit` ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat
* Annotations
  * @throws (classOf[java.io.IOException])


### `final def asInstanceOf[T0]: T0`                                         ###

* Definition Classes
  * Any


### `def clone(): AnyRef`                                                    ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `def computeSplitSize(arg0: Long, arg1: Long, arg2: Long): Long`         ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat


### `def createPool(arg0: <repeated...>[PathFilter]): Unit`                  ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat


### `def createPool(arg0: List[PathFilter]): Unit`                           ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat


### `def createRecordReader(split: InputSplit, taContext: TaskAttemptContext): CombineFileRecordReader[String, PortableImagePlus]` ###

* Definition Classes
  * ImagePlusFileInputFormat → StreamFileInputFormat → CombineFileInputFormat →
    InputFormat


### `final def eq(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def equals(arg0: Any): Boolean`                                         ###

* Definition Classes
  * AnyRef → Any


### `def finalize(): Unit`                                                   ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (classOf[java.lang.Throwable])


### `def getBlockIndex(arg0: Array[BlockLocation], arg1: Long): Int`         ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getFileBlockLocations(arg0: FileSystem, arg1: FileStatus): Array[BlockLocation]` ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat
* Annotations
  * @throws (classOf[java.io.IOException])


### `def getFormatMinSplitSize(): Long`                                      ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat


### `def getSplits(arg0: JobContext): List[InputSplit]`                      ###

* Definition Classes
  * CombineFileInputFormat → FileInputFormat → InputFormat
* Annotations
  * @throws (classOf[java.io.IOException])


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def isSplitable(context: JobContext, file: Path): Boolean`              ###

* Attributes
  * protected
* Definition Classes
  * StreamFileInputFormat → CombineFileInputFormat → FileInputFormat


### `def listStatus(arg0: JobContext): List[FileStatus]`                     ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat
* Annotations
  * @throws (classOf[java.io.IOException])


### `def makeSplit(arg0: Path, arg1: Long, arg2: Long, arg3: Array[String]): FileSplit` ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * FileInputFormat


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def setMaxSplitSize(arg0: Long): Unit`                                  ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat


### `def setMinPartitions(context: JobContext, minPartitions: Int): Unit`    ###

* Definition Classes
  * StreamFileInputFormat


### `def setMinSplitSizeNode(arg0: Long): Unit`                              ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat


### `def setMinSplitSizeRack(arg0: Long): Unit`                              ###

* Attributes
  * protected[org.apache.hadoop.mapreduce.lib.input]
* Definition Classes
  * CombineFileInputFormat


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * AnyRef → Any


### `final def wait(): Unit`                                                 ###

* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `final def wait(arg0: Long): Unit`                                       ###

* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `final def wait(arg0: Long, arg1: Int): Unit`                            ###

* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)

