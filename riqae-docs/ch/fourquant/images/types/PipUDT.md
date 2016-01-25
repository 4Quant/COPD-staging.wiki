
#                       ch.fourquant.images.types.PipUDT                       #

```scala
class PipUDT extends UserDefinedType[PortableImagePlus]
```

the Sparksql user-defined type for the the PortableImagePlus stores the pip as
the log (as plain text json) and the array the array is just an object which
will then be recognized by the array to imageplus conversion


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new PipUDT()`                                                           ###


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


### `def asNullable: PipUDT`                                                 ###

* Definition Classes
  * PipUDT → UserDefinedType → DataType


### `def clone(): AnyRef`                                                    ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `def defaultSize: Int`                                                   ###

* Definition Classes
  * UserDefinedType → DataType


### `def deserialize(datum: Any): PortableImagePlus`                         ###

* Definition Classes
  * PipUDT → UserDefinedType


### `final def eq(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def equals(o: Any): Boolean`                                            ###

* Definition Classes
  * PipUDT → AnyRef → Any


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
  * PipUDT → AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def json: String`                                                       ###

* Definition Classes
  * DataType


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def prettyJson: String`                                                 ###

* Definition Classes
  * DataType


### `def pyUDT: String`                                                      ###

* Definition Classes
  * UserDefinedType


### `def serialize(obj: Any): Row`                                           ###

* Definition Classes
  * PipUDT → UserDefinedType


### `def simpleString: String`                                               ###

* Definition Classes
  * DataType


### `def sqlType: StructType`                                                ###

some serious cargo-cult, no idea hwo this is actually used *

* Definition Classes
  * PipUDT → UserDefinedType


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * AnyRef → Any


### `def typeName: String`                                                   ###

* Definition Classes
  * PipUDT → DataType


### `def userClass: Class[PortableImagePlus]`                                ###

* Definition Classes
  * PipUDT → UserDefinedType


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

