
#                            fourquant.imagej.scOps                            #

```scala
object scOps
```

Tools for making previewing and exploring data in FIJI from Spark easy


--------------------------------------------------------------------------------
                            Deprecated Value Members
--------------------------------------------------------------------------------


### `implicit def ImagePlusToPortableImagePlus(imp: ImagePlus): PortableImagePlus` ###

* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0)_ should be avoided, but makes some operations easier


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `implicit class ImageJFriendlySQLContext extends AnyRef`                 ###


### `implicit class ImageJFriendlySparkContext extends AnyRef`               ###

Add imageplus reader to the sparkcontext


### `case class ImageJSettings(ijPath: String, showGui: Boolean = false, runLaunch: Boolean = true, record: Boolean = false) extends FijiInit with Product with Serializable` ###

A class which hangs around and keeps all of the imagej settings (so they can be
sent to workers)

* ijPath
  *
* showGui
  *


### `implicit class ijIORDD[A, B <: PortableImagePlus] extends AnyRef`       ###

The IO operations for an ImageJ based RDD object

* A
  * the type of the key (usually string or path, can also contain identifiers)
* B
  * portableimageplus or a subclass


### `implicit class ijOpsRDD[A, B <: PortableImagePlus] extends AnyRef`      ###

Just the operations on the imageplus objects

* A
  *
* B
  *


### `implicit class imageJSparkContext extends AnyRef`                       ###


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


### `def SetupImageJInPartition(ijs: ImageJSettings): Unit`                  ###


### `def StartFiji(ijPath: String, show: Boolean = false, runLaunch: Boolean = true, record: Boolean = true): Unit` ###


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


### `val forceHeadless: Boolean`                                             ###


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getLastCommand(): Array[String]`                                    ###


### `def getLastCommandAsSweepInput(): String`                               ###


### `def getRecentCommand(): String`                                         ###


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def loadImages(path: String, partitions: Int)(implicit sc: SparkContext, ijs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def pushImages(paths: Array[String], partitions: Int, parallel: Boolean = true)(implicit sc: SparkContext, ijs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###

Push the list of images from the driver machine to the Spark Cluster (only if
they are not available on the cluster / shared file system

* paths
  *
* parallel
  * load images on driver machine in parallel (much faster)
* ijs
  * imagej setup information
* returns
  * a list of images in an RDD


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

