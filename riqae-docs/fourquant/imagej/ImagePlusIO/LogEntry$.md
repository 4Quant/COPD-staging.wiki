
#                    fourquant.imagej.ImagePlusIO.LogEntry                    #

```scala
object LogEntry extends Serializable
```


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


### `def apply(opType: PIPOps, opTool: PIPTools, opVal: String, opArgs: String): LogEntry` ###


### `def apply(opType: PIPOps, opTool: PIPTools, opVal: String, opArgs: String, oldLog: Array[LogEntry]): LogEntry` ###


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


### `def create(srcImg: ImagePlus): LogEntry`                                ###


### `def create(fromSrc: String, srcInfo: String): LogEntry`                 ###


### `def createFromArray(srcName: String, srcArray: AnyRef): LogEntry`       ###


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


### `implicit val formats: DefaultFormats.type`                              ###


### `def fromJSON(inJSON: JValue): LogEntry`                                 ###


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getInfoFromImagePlus(ip: ImagePlus): Array[String]`                 ###


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `def ijRun(cmd: String, args: String): LogEntry`                         ###


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def loadImages(loadCmd: String, loadPath: String): LogEntry`            ###

record the loading of the images

* loadCmd
  * the command used to load (this is usually the name of the sparkcontext
    method)
* loadPath
  * the path being loaded (currently as a string)
* returns
  * a log entry of the loading event


### `def mergeEntry(mergeName: String, mergeArgs: String, mergeLog: ImageLog): LogEntry` ###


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

