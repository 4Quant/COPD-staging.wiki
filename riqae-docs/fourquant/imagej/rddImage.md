
#                          fourquant.imagej.rddImage                          #

```scala
class rddImage extends ImageStack
```


--------------------------------------------------------------------------------
                            Deprecated Value Members
--------------------------------------------------------------------------------


### `def addUnsignedShortSlice(arg0: String, arg1: Any): Unit`               ###

* Definition Classes
  * ImageStack
* Annotations
  * @deprecated
* Deprecated
  * _(Since version)_ see corresponding Javadoc for more information.


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new rddImage()`                                                         ###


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


### `def addSlice(arg0: ImageProcessor): Unit`                               ###

* Definition Classes
  * ImageStack


### `def addSlice(arg0: String, arg1: Any): Unit`                            ###

* Definition Classes
  * ImageStack


### `def addSlice(arg0: String, arg1: ImageProcessor): Unit`                 ###

* Definition Classes
  * ImageStack


### `def addSlice(arg0: String, arg1: ImageProcessor, arg2: Int): Unit`      ###

* Definition Classes
  * ImageStack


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


### `def convertToFloat(): ImageStack`                                       ###

* Definition Classes
  * ImageStack


### `def crop(arg0: Int, arg1: Int, arg2: Int, arg3: Int, arg4: Int, arg5: Int): ImageStack` ###

* Definition Classes
  * ImageStack


### `def deleteLastSlice(): Unit`                                            ###

* Definition Classes
  * ImageStack


### `def deleteSlice(arg0: Int): Unit`                                       ###

* Definition Classes
  * ImageStack


### `def drawSphere(arg0: Double, arg1: Int, arg2: Int, arg3: Int): Unit`    ###

* Definition Classes
  * ImageStack


### `def duplicate(): ImageStack`                                            ###

* Definition Classes
  * ImageStack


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


### `def getBitDepth(): Int`                                                 ###

* Definition Classes
  * ImageStack


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getColorModel(): ColorModel`                                        ###

* Definition Classes
  * ImageStack


### `def getHeight(): Int`                                                   ###

* Definition Classes
  * ImageStack


### `def getImageArray(): Array[AnyRef]`                                     ###

* Definition Classes
  * ImageStack


### `def getPixels(arg0: Int): AnyRef`                                       ###

* Definition Classes
  * ImageStack


### `def getProcessor(arg0: Int): ImageProcessor`                            ###

* Definition Classes
  * ImageStack


### `def getRoi(): Rectangle`                                                ###

* Definition Classes
  * ImageStack


### `def getShortSliceLabel(arg0: Int): String`                              ###

* Definition Classes
  * ImageStack


### `def getSize(): Int`                                                     ###

* Definition Classes
  * ImageStack


### `def getSliceLabel(arg0: Int): String`                                   ###

* Definition Classes
  * ImageStack


### `def getSliceLabels(): Array[String]`                                    ###

* Definition Classes
  * ImageStack


### `final def getVoxel(arg0: Int, arg1: Int, arg2: Int): Double`            ###

* Definition Classes
  * ImageStack


### `def getVoxels(arg0: Int, arg1: Int, arg2: Int, arg3: Int, arg4: Int, arg5: Int, arg6: Array[Float]): Array[Float]` ###

* Definition Classes
  * ImageStack


### `def getVoxels(arg0: Int, arg1: Int, arg2: Int, arg3: Int, arg4: Int, arg5: Int, arg6: Array[Float], arg7: Int): Array[Float]` ###

* Definition Classes
  * ImageStack


### `def getWidth(): Int`                                                    ###

* Definition Classes
  * ImageStack


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `def isHSB(): Boolean`                                                   ###

* Definition Classes
  * ImageStack


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def isRGB(): Boolean`                                                   ###

* Definition Classes
  * ImageStack


### `def isVirtual(): Boolean`                                               ###

* Definition Classes
  * ImageStack


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def setColorModel(arg0: ColorModel): Unit`                              ###

* Definition Classes
  * ImageStack


### `def setPixels(arg0: Any, arg1: Int): Unit`                              ###

* Definition Classes
  * ImageStack


### `def setProcessor(arg0: ImageProcessor, arg1: Int): Unit`                ###

* Definition Classes
  * ImageStack


### `def setRoi(arg0: Rectangle): Unit`                                      ###

* Definition Classes
  * ImageStack


### `def setSliceLabel(arg0: String, arg1: Int): Unit`                       ###

* Definition Classes
  * ImageStack


### `final def setVoxel(arg0: Int, arg1: Int, arg2: Int, arg3: Double): Unit` ###

* Definition Classes
  * ImageStack


### `def setVoxels(arg0: Int, arg1: Int, arg2: Int, arg3: Int, arg4: Int, arg5: Int, arg6: Array[Float]): Unit` ###

* Definition Classes
  * ImageStack


### `def setVoxels(arg0: Int, arg1: Int, arg2: Int, arg3: Int, arg4: Int, arg5: Int, arg6: Array[Float], arg7: Int): Unit` ###

* Definition Classes
  * ImageStack


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * ImageStack → AnyRef → Any


### `def trim(): Unit`                                                       ###

* Definition Classes
  * ImageStack


### `def update(arg0: ImageProcessor): Unit`                                 ###

* Definition Classes
  * ImageStack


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

