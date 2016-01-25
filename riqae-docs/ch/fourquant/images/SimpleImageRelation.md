
#                   ch.fourquant.images.SimpleImageRelation                   #

```scala
case class SimpleImageRelation(baseRDD: () ⇒ RDD[(String, PortableImagePlus)])(sqlContext: SQLContext) extends BaseRelation with TableScan with Serializable with Product
```


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new SimpleImageRelation(baseRDD: () ⇒ RDD[(String, PortableImagePlus)])(sqlContext: SQLContext)` ###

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
  * SimpleImageRelation → TableScan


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


### `def schema: StructType`                                                 ###

* Definition Classes
  * SimpleImageRelation → BaseRelation


### `def sizeInBytes: Long`                                                  ###

* Definition Classes
  * BaseRelation


### `val sqlContext: SQLContext`                                             ###

* Definition Classes
  * SimpleImageRelation → BaseRelation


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

