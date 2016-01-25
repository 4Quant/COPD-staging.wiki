
#                        fourquant.imagej.SQLFunctions                        #

```scala
object SQLFunctions extends Serializable
```

Created by mader on 1/25/16.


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


### `object debugUdfs extends Serializable`                                  ###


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


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def registerDebugFunctions(sq: SQLContext): UserDefinedFunction`        ###

Add the debugging functions to the context

* sq
  *
* returns
  *


### `def registerImageJ(sq: SQLContext, fs: ImageJSettings): Unit`           ###

add all the needed imagej related udfs to the sqlcontext

* sq
  * the sqlcontext to add the functions to
* fs
  * the base imagejsettings to ensure it has been properly initialized


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * AnyRef → Any


### `object udfs extends Serializable`                                       ###

The collection of functions added to SQL for dealing with ImageJ functionality.
This is made so there will automatically be a documented list of them.

* Note
  * TODO add analyze particles, TODO add some io and other useful operations
    here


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

