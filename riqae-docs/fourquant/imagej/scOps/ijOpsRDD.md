
#                       fourquant.imagej.scOps.ijOpsRDD                       #

```scala
implicit class ijOpsRDD[A, B <: PortableImagePlus] extends AnyRef
```

Just the operations on the imageplus objects

* A
  *
* B
  *


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ijOpsRDD(inRDD: RDD[(A, B)])(implicit arg0: ClassTag[A], arg1: ClassTag[B])` ###

* inRDD
  *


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


### `def getStatistics(): RDD[(A, ImageStatistics)]`                         ###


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


### `def runAll(cmd: String, args: String = "")(implicit fs: ImageJSettings): RDD[(A, PortableImagePlus)]` ###

Runs the given command and arguments on all of the images in a list

* cmd
  * the imagej macro-style command to run (example "Add Noise")
* args
  * the arguments for the macro-style command (example "radius=3")
* returns
  * the updated images (lazy evaluated)


### `def runRange(cmd: String, startingArgs: String, endingArgs: String, steps: Int = 5)(implicit fs: ImageJSettings): RDD[(String, PortableImagePlus)]` ###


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

