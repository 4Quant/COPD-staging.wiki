
#                  fourquant.imagej.scOps.imageJSparkContext                  #

```scala
implicit class imageJSparkContext extends AnyRef
```


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new imageJSparkContext(sc: SparkContext)`                               ###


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


### `def createEmptyImages[A](prefix: String, imgs: Int, width: Int, height: Int, indFun: (Int) ⇒ A, ijs: Option[ImageJSettings] = None)(implicit arg0: ClassTag[A]): RDD[(String, PortableImagePlus)]` ###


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


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def loadImages(path: String, partitions: Int)(implicit ijs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###


### `def loadImagesDriver(paths: Array[String], partitions: Int, parallel: Boolean = true)(implicit ijs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###

load images which are only available on the driver machine to the cluster
(useful in cloud situtations where much of the data is located locally)

* paths
  * list of files to load
* partitions
  * number of partitions of the data on the cluster
* parallel
  * use a parallel array map implementation to load with multiple threads on the
    driver (might be unsafe for some filetypes
* returns
  * imageplus rdd


### `def loadImagesLocally(paths: Array[String], partitions: Int)(implicit ijs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###

to load images available on a local (shared with all workers) filesystem

* paths
  * the list of paths to open
* partitions
  * desired partition count
* ijs
  * settings for configuring imagej
* returns
  * imageplus rdd


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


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

