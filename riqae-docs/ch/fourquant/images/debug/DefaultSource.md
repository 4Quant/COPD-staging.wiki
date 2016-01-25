
#                   ch.fourquant.images.debug.DefaultSource                   #

```scala
class DefaultSource extends AbstractImageSource
```

Created by mader on 10/9/15.


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new DefaultSource()`                                                    ###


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


### `def createRelation(sq: SQLContext, parameters: Map[String, String]): BaseRelation` ###

* Definition Classes
  * AbstractImageSource → RelationProvider


### `def createRelation(sq: SQLContext, mode: SaveMode, parameters: Map[String, String], data: DataFrame): BaseRelation` ###

* Definition Classes
  * AbstractImageSource → CreatableRelationProvider


### `def createTestImages(sc: SparkContext, parameters: Map[String, String]): () ⇒ RDD[(String, PortableImagePlus)]` ###

* Definition Classes
  * AbstractImageSource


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


### `def makeRelation(sq: SQLContext, path: String, pm: Map[String, String]): Product with Serializable with BaseRelation with TableScan` ###

* Definition Classes
  * AbstractImageSource


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def parseArguments(pm: Map[String, String]): Map[String, String]`       ###

* Definition Classes
  * AbstractImageSource


### `def readImagesFromPath(sc: SparkContext, path: String, parameters: Map[String, String]): () ⇒ RDD[(String, PortableImagePlus)]` ###

* Definition Classes
  * DefaultSource → AbstractImageSource


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `var tableType: String`                                                  ###

* Definition Classes
  * AbstractImageSource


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

