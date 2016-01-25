
#                   ch.fourquant.images.AbstractImageSource                   #

```scala
abstract class AbstractImageSource extends RelationProvider with CreatableRelationProvider
```

Provides access to Image data from pure SQL statements (i.e. for users of the
JDBC server).


--------------------------------------------------------------------------------
                             Abstract Value Members
--------------------------------------------------------------------------------


### `abstract def readImagesFromPath(sc: SparkContext, path: String, parameters: Map[String, String]): () ⇒ RDD[(String, PortableImagePlus)]` ###


--------------------------------------------------------------------------------
                             Concrete Value Members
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


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `var tableType: String`                                                  ###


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


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new AbstractImageSource()`                                              ###

