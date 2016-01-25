
#                         fourquant.imagej.IJHistogram                         #

```scala
case class IJHistogram(bin_centers: Array[Double], counts: Array[Int]) extends Product with Serializable
```

A class for storing histogram information


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new IJHistogram(bin_centers: Array[Double], counts: Array[Int])`        ###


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


### `def -(ij2: IJHistogram): Double`                                        ###

Histogram subtraction for a simple distance metric

* ij2
  * the compared distance metric
* returns
  * the difference between bins normalized by the total number of pixels (0..1)

* Annotations
  * @Experimental ()


### `final def ==(arg0: Any): Boolean`                                       ###

* Definition Classes
  * Any


### `final def ==(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def asInstanceOf[T0]: T0`                                         ###

* Definition Classes
  * Any


### `val bin_centers: Array[Double]`                                         ###


### `def clone(): AnyRef`                                                    ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `val counts: Array[Int]`                                                 ###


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


### `def interp(newMin: Double, newMax: Double, newCount: Int): IJHistogram` ###


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def normalized_counts(): Array[Double]`                                 ###


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toPairs(): Array[(Double, Int)]`                                    ###


### `def toString(): String`                                                 ###

* Definition Classes
  * IJHistogram → AnyRef → Any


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

