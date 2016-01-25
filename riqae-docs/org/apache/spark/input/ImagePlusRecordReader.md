
#                 org.apache.spark.input.ImagePlusRecordReader                 #

```scala
class ImagePlusRecordReader extends StreamBasedRecordReader[PortableImagePlus]
```


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ImagePlusRecordReader(split: CombineFileSplit, context: TaskAttemptContext, index: Integer)` ###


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


### `def close(): Unit`                                                      ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader → Closeable → AutoCloseable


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


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getCurrentKey(): String`                                            ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader


### `def getCurrentValue(): PortableImagePlus`                               ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader


### `def getProgress(): Float`                                               ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `def initialize(split: InputSplit, context: TaskAttemptContext): Unit`   ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def nextKeyValue(): Boolean`                                            ###

* Definition Classes
  * StreamBasedRecordReader → RecordReader


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def parseStream(inStream: PortableDataStream): PortableImagePlus`       ###

* Definition Classes
  * ImagePlusRecordReader → StreamBasedRecordReader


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

