
#                    fourquant.imagej.scOps.ImageJSettings                    #

```scala
case class ImageJSettings(ijPath: String, showGui: Boolean = false, runLaunch: Boolean = true, record: Boolean = false) extends FijiInit with Product with Serializable
```

A class which hangs around and keeps all of the imagej settings (so they can be
sent to workers)

* ijPath
  *
* showGui
  *


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ImageJSettings(ijPath: String, showGui: Boolean = false, runLaunch: Boolean = true, record: Boolean = false)` ###

* ijPath
  *
* showGui
  *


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


### `final def eq(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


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


### `val ijPath: String`                                                     ###


### `def initElementCount(): Int`                                            ###

The number of elements in the first grouping, the elements are divided over
initPartitionCount partitions

* returns
  * per default 100 but can be lower for many cases


### `def initPartitionCount(): Int`                                          ###

The initial number of partitions to create

* returns
  * default is 30, but can be overridden for other cluster configurations


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `val record: Boolean`                                                    ###


### `val runLaunch: Boolean`                                                 ###


### `def setupFiji(): Unit`                                                  ###

* Definition Classes
  * ImageJSettings → FijiInit


### `def setupSpark(sc: SparkContext, partRun: Boolean = false): Unit`       ###

* Definition Classes
  * ImageJSettings → FijiInit


### `val showGui: Boolean`                                                   ###


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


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

