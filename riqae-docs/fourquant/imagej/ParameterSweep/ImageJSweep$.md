
#                 fourquant.imagej.ParameterSweep.ImageJSweep                 #

```scala
object ImageJSweep extends Serializable
```

Created by mader on 3/3/15.


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `implicit class argMap extends AnyRef`                                   ###

just a useful class for pulling argument values from a map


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


### `def ImageJMacroStepsToSweep(inSteps: Array[String], steps: Int = 5, cartesian: Boolean = true, distinct: Boolean = true, delim: String = "-"): Array[String]` ###

* inSteps
  * the steps of macro arguments
* steps
  * how many steps between start and end
* cartesian
  * cross argument list (steps**arguments instead of steps)
* distinct
  * keep only distinct elements in the arguments (allows interpolation for 2+
    steps if there are only 2 unique values
* returns
  *


### `def SweepToPath(sweepSteps: Array[String], newDirectories: Boolean = true, removeStatic: Boolean = true, delim: String): Array[String]` ###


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


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def macroParseArgs(inArgs: Array[String], delim: String): Map[String, Array[String]]` ###

* Attributes
  * protected[fourquant.imagej.ParameterSweep]


### `def macroParseArgs(startArgs: String, endArgs: String, delim: String): Map[String, Array[String]]` ###

A parameter sweep based on 2 sets of arguments

* startArgs
  * the starting set of macro arguments
* endArgs
  * the final set of macro arguements
* returns
  * a parse list of arguments

* Attributes
  * protected[fourquant.imagej.ParameterSweep]
* Note
  * if the value of an argument is an integer 1 (vs 1.0) it will be treated as
    if this value MUST be an integer)


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def parseArgsWithDelim(argList: String, sptChar: String = "-"): Map[String, String]` ###


### `def sweepArgs(parseArgs: Map[String, Array[String]], prefix: String, steps: Int = 5, cartesian: Boolean = true, distinct: Boolean = true): Array[String]` ###

* parseArgs
  * the parse arguments from macroParseArgs
* steps
  * how many steps between start and end
* cartesian
  * cross argument list (steps**arguments instead of steps)
* distinct
  * keep only distinct elements in the arguments (allows interpolation for 2+
    steps if there are only 2 unique values
* returns
  * a list of macro arguments to use

* Attributes
  * protected[fourquant.imagej.ParameterSweep]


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

