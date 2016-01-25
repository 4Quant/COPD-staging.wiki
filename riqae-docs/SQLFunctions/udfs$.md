
#                      fourquant.imagej.SQLFunctions.udfs                      #

```scala
object udfs extends Serializable
```

The collection of functions added to SQL for dealing with ImageJ functionality.
This is made so there will automatically be a documented list of them.

* Note
  * TODO add analyze particles, TODO add some io and other useful operations
    here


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


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `def hist(s: PortableImagePlus): HistogramCC`                            ###

Calculate the histogram of the given image using an automatically determined bin
collection

* s
  * the input image to run on
* returns
  * a histogram in the form of HistogramCC taken on the
    PortableImagePlus.getArray()


### `def hist3(s: PortableImagePlus, minVal: Double, maxVal: Double, bins: Int): HistogramCC` ###

Calculate a histgram with a fixed bin set on the current image

* s
  * the image to calculate the histogram on
* minVal
  * the minimum value
* maxVal
  * the maximum value
* bins
  * the number of bins
* returns
  * a histogram of type HistogramCC


### `def hist_compare(s1: PortableImagePlus, s2: PortableImagePlus): Double` ###

Compare the histogram of two images by bin-wise differences

* s1
  * the base image
* s2
  * the image to compare it to
* returns
  * the difference between the bins


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def mean(s: PortableImagePlus): Double`                                 ###

Calculate the mean of an image

* s
  * the current image
* returns
  * the mean values as double TODO switch to standard statistics


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def run(s: PortableImagePlus, cmd: String): PortableImagePlus`          ###

Run a plugin without arguments on a given image

* s
  * the image to run the plugin on
* cmd
  * the name of the plugin / operation
* returns
  * a new image after this has been performed (duplicated)


### `def run2(s: PortableImagePlus, cmd: String, args: String): PortableImagePlus` ###

Run's an imagej plugin (macro style) on an image with arguments

* s
  * the image to process (as PortableImagePlus
* cmd
  * the plugin or command name to run
* args
  * the arguments to give this plugin
* returns
  * a new image with the output


### `def runtable(s: PortableImagePlus, cmd: String, args: String): IJResultsTable` ###

Run a function on an image and return the ResultsTable

* s
  * the image to process
* cmd
  * the plugin to run
* args
  * the arguments to give it (can be empty)
* returns
  * the table IJResultsTable of results after the plugin is run


### `def scale(s: PortableImagePlus, scFactor: Double): PortableImagePlus`   ###

Scale the image by a factor

* s
  * the image to scale
* scFactor
  * the factor to scale by
* returns
  * a new image with the scaling


### `def shape(s: PortableImagePlus): String`                                ###

Run a shape (component-labeling based) on the image

* s
  *
* returns
  * a string with all the shape information TODO make shape an udt as well

* Note
  * see PortableImagePlus.analyzeParticles()


### `def stats(s: PortableImagePlus): ImageStatistics`                       ###

Get the statistics of the current image

* s
  * the image
* returns
  * an ImageStatistics with the information.


### `def subtract(s: PortableImagePlus, t: PortableImagePlus): PortableImagePlus` ###

Calculates the absolute difference between two images

* s
  * the input image
* t
  * the image to subtract
* returns
  * a new image PortableImagePlus with the result

* Note
  * see PortableImagePlus.subtract()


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

