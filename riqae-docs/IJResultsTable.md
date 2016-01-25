
#                       fourquant.imagej.IJResultsTable                       #

```scala
case class IJResultsTable(header: Array[String], rows: IndexedSeq[Array[Double]]) extends Product with Serializable
```

Created by mader on 1/28/15.

* Annotations
  * @SQLUserDefinedType ()


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new IJResultsTable(header: Array[String], rows: IndexedSeq[Array[Double]])` ###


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


### `def getColumn(nm: String): Option[IndexedSeq[Double]]`                  ###


### `def getRowValues(rowId: Int): Option[Map[String, Double]]`              ###


### `val header: Array[String]`                                              ###


### `lazy val hmap: Map[String, Int]`                                        ###


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def max(colName: String): Option[Double]`                               ###

The maximum value of a column (if it exists)

* colName
  *
* returns
  *


### `def mean(colName: String): Option[Double]`                              ###

The mean value of a column

* colName
  *
* returns
  *


### `def min(colName: String): Option[Double]`                               ###

The minimum value of a column (if it exists)

* colName
  *
* returns
  *


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def numObjects: Int`                                                    ###


### `val rows: IndexedSeq[Array[Double]]`                                    ###


### `def sum(colName: String): Option[Double]`                               ###

The sum of a column (if it exists)

* colName
  *
* returns
  *


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * IJResultsTable → AnyRef → Any


### `def toString(xrows: Int = 5, xcols: Int = 5): String`                   ###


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

