
#                   fourquant.imagej.ParameterSweep.StepType                   #

```scala
object StepType extends Enumeration
```


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `type StepType = Value`                                                  ###


### `class Val extends Value with Serializable`                              ###

* Attributes
  * protected
* Definition Classes
  * Enumeration
* Annotations
  * @SerialVersionUID (-3501153230598116017L)


### `abstract class Value extends Ordered[Value] with Serializable`          ###

* Definition Classes
  * Enumeration
* Annotations
  * @SerialVersionUID (7091335633555234129L)


### `class ValueSet extends AbstractSet[Value] with SortedSet[Value] with SortedSetLike[Value, ValueSet] with Serializable` ###

* Definition Classes
  * Enumeration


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


### `val IntLinStep: Value`                                                  ###


### `val LinStep: Value`                                                     ###


### `val LogStep: Value`                                                     ###


### `val SqrtStep: Value`                                                    ###


### `final def Value(i: Int): Value`                                         ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def Value(i: Int, name: String): Value`                           ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def Value(name: String): Value`                                   ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def Value: Value`                                                 ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def apply(x: Int): Value`                                         ###

* Definition Classes
  * Enumeration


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


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getStep(curParm: vargVar, i: Int): Double`                          ###

Get the nth step using whatever approach has been selected


### `def getStr(curParm: vargVar, v: Double): String`                        ###

Get a string representation of the step (parseInt does not like decimals)


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `final def maxId: Int`                                                   ###

* Definition Classes
  * Enumeration


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `var nextId: Int`                                                        ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `var nextName: Iterator[String]`                                         ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def readResolve(): AnyRef`                                              ###

* Attributes
  * protected
* Definition Classes
  * Enumeration


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * Enumeration → AnyRef → Any


### `def values: ValueSet`                                                   ###

* Definition Classes
  * Enumeration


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


### `final def withName(s: String): Value`                                   ###

* Definition Classes
  * Enumeration

