
#                  ch.fourquant.images.AbstractImageRelation                  #

```scala
case class AbstractImageRelation[A <: Product](baseRDD: () ⇒ RDD[(String, PortableImagePlus)], pipToProd: (String, PortableImagePlus) ⇒ A)(sqlContext: SQLContext)(implicit evidence$1: scala.reflect.api.JavaUniverse.TypeTag[A], evidence$2: ClassTag[A]) extends BaseRelation with TableScan with Serializable with Product
```

This is a very basic implementation of the BaseRelation for Images.

* A
  * The type parameter allows for the exact specification of the table to be
    flexibly controlled based on what is needed and what other metadata is
    available
* baseRDD
  *
* pipToProd
  *
* sqlContext
  *


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new AbstractImageRelation(baseRDD: () ⇒ RDD[(String, PortableImagePlus)], pipToProd: (String, PortableImagePlus) ⇒ A)(sqlContext: SQLContext)(implicit arg0: scala.reflect.api.JavaUniverse.TypeTag[A], arg1: ClassTag[A])` ###

* baseRDD
  *
* pipToProd
  *
* sqlContext
  *

* Attributes
  * protected[ch.fourquant]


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


### `val baseRDD: () ⇒ RDD[(String, PortableImagePlus)]`                     ###


### `def buildScan(): RDD[Row]`                                              ###

* Definition Classes
  * AbstractImageRelation → TableScan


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


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def needConversion: Boolean`                                            ###

* Definition Classes
  * BaseRelation


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `val pipToProd: (String, PortableImagePlus) ⇒ A`                         ###


### `def schema: StructType`                                                 ###

* Definition Classes
  * AbstractImageRelation → BaseRelation


### `def sizeInBytes: Long`                                                  ###

* Definition Classes
  * BaseRelation


### `val sqlContext: SQLContext`                                             ###

* Definition Classes
  * AbstractImageRelation → BaseRelation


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

