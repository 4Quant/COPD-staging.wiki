
#                    fourquant.imagej.ImagePlusIO.ImageLog                    #

```scala
case class ImageLog(ilog: ArrayBuffer[LogEntry]) extends Product with Serializable
```

A class for keeping track of the transformations applied to an image

* ilog
  *


--------------------------------------------------------------------------------
                            Deprecated Value Members
--------------------------------------------------------------------------------


### `def toJsStrArray(): Array[String]`                                      ###

Each entry as a json string

* returns
  *

* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0)_ With toJSONString this shouldn't be needed


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ImageLog(oldlog: Iterable[LogEntry])`                               ###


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


### `def addComment(comment: String): Unit`                                  ###


### `def appendAndCopy(le: LogEntry): ImageLog`                              ###

Add a new entry and create a new imagelog

* le
  * the entry to be added
* returns
  * a new list


### `def apply(index: Int): LogEntry`                                        ###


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


### `def copy(): ImageLog`                                                   ###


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


### `def headOption: Option[LogEntry]`                                       ###


### `val ilog: ArrayBuffer[LogEntry]`                                        ###


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def log_eq(log2: ImageLog): Boolean`                                    ###

two logs are equal iff they have the same length and are elements are equal

* log2
  *
* returns
  *


### `def log_eq(log2: Iterable[LogEntry]): Boolean`                          ###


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


### `def toJSON(): JValue`                                                   ###


### `def toJSONString(): String`                                             ###

The entire list as a JSON string

* returns
  *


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

