
#                         fourquant.imagej.IJHistogram                         #

```scala
object IJHistogram extends Serializable
```


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `implicit class RobustImagePlus extends AnyRef`                          ###

Prevents acquiring a imageprocessor (like 32-bit) which is incapable of creating
useful, histogram, requires updating soon


### `implicit class RobustImageProcessor extends AnyRef`                     ###

Since the ImageProcessor class throws back nulls, improperly sized arrays and
all sorts of unusable garbage some of the functions need to be improved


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


### `val PERMISSIVE: Boolean`                                                ###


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


### `def fromIJ(inImg: Option[ImagePlus] = None, inRange: Option[(Double, Double)] = None, bins: Int = 60000): IJHistogram` ###


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `def histConverter(recCents: Array[Double], recCount: Array[Int], newCents: Array[Double]): Array[Int]` ###

convert one spacing of histogram to another (very discrete)

* recCents
  *
* recCount
  *
* newCents
  *
* returns
  *


### `val histInterpCount: Int`                                               ###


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

