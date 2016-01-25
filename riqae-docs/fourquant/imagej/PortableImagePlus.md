
#                      fourquant.imagej.PortableImagePlus                      #

```scala
class PortableImagePlus extends Serializable
```

Since ImagePlus is not serializable this class allows for it to be serialized
and thus used in operations besides map in Spark.

* Annotations
  * @SQLUserDefinedType ()


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new PortableImagePlus(inProc: ImageProcessor, oldLog: ImageLog)`        ###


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


### `def ++(ip2: PortableImagePlus): PortableImagePlus`                      ###


### `final def ==(arg0: Any): Boolean`                                       ###

* Definition Classes
  * Any


### `final def ==(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def analyzeParticles(): IJResultsTable`                                 ###

* Annotations
  * @Experimental ()


### `final def asInstanceOf[T0]: T0`                                         ###

* Definition Classes
  * Any


### `def average(ip2: PortableImagePlus, rescale: Double = 2): PortableImagePlus` ###

average two portableimageplus objects together

* ip2
  * second image
* rescale
  * is the rescaling factor for the combined pixels
* returns
  * new image with average values

* Annotations
  * @Experimental ()
* Note
  * works for floating point images of the same size


### `var baseData: Either[ImagePlus, AnyRef]`                                ###

either an array of the correct type or an imageplus object


### `def clone(): AnyRef`                                                    ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `lazy val curArr: AnyRef`                                                ###


### `lazy val curImg: ImagePlus`                                             ###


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


### `def getArray(): AnyRef`                                                 ###


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getHistogram(range: Option[(Double, Double)] = None, bins: Int = IJHistogram.histInterpCount): IJHistogram` ###

Create a histogram for the given image

* range
  * the minimum and maximum values for the histogram
* bins
  * the number of bins
* returns
  * a histogram case class (compatible with SQL)

* Annotations
  * @Experimental ()


### `def getImageStatistics(): ImageStatistics`                              ###


### `def getImg(): ImagePlus`                                                ###


### `def getMeanValue(): Double`                                             ###


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `var imgLog: ImageLog`                                                   ###


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def multiply(rescale: Double): PortableImagePlus`                       ###

* Annotations
  * @Experimental ()


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `val pipStoreSerialization: Boolean`                                     ###


### `def run(cmd: String, args: String = ""): PortableImagePlus`             ###

Run a plugin and return a new image

* cmd
  * the name of the command
* args
  * the arguments (optional)
* returns
  *


### `def runAsPlugin(cmd: String, args: String = ""): Either[PlugIn, PlugInFilter]` ###


### `def runWithTable(cmd: String, args: String = ""): (PortableImagePlus, IJResultsTable)` ###

get the image and the table

* cmd
  *
* args
  *
* returns
  * an image and a table


### `def subtract(bgImage: PortableImagePlus): PortableImagePlus`            ###

* Annotations
  * @Experimental ()


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def toString(): String`                                                 ###

* Definition Classes
  * PortableImagePlus → AnyRef → Any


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

