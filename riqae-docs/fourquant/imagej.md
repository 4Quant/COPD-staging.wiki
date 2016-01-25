
#                               fourquant.imagej                               #

```scala
package imagej
```


--------------------------------------------------------------------------------

--------------------------------------------------------------------------------


### `object ImgStat extends Serializable`                                    ###

If it has the same name, some scalac things get angry, probably a bug of some
sorts Error:scalac: error while loading ImageStatistics, illegal class file
dependency between 'object ImageStatistics' and 'class ImageStatistics'


### `object PIP extends Serializable`                                        ###


### `class rddImage extends ImageStack`                                      ###


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `trait FijiInit extends AnyRef`                                          ###


### `case class IJHistogram(bin_centers: Array[Double], counts: Array[Int]) extends Product with Serializable` ###

A class for storing histogram information


### `case class IJResultsTable(header: Array[String], rows: IndexedSeq[Array[Double]]) extends Product with Serializable` ###

Created by mader on 1/28/15.

* Annotations
  * @SQLUserDefinedType ()


### `class ImagePlusIO extends AnyRef`                                       ###

Created by mader on 1/16/15.


### `case class ImageStatistics(min: Double, mean: Double, stdDev: Double, max: Double, pts: Long) extends Serializable with Product with Serializable` ###

* Annotations
  * @SQLUserDefinedType ()


### `class PortableImagePlus extends Serializable`                           ###

Since ImagePlus is not serializable this class allows for it to be serialized
and thus used in operations besides map in Spark.

* Annotations
  * @SQLUserDefinedType ()


### `class Spiji extends AnyRef`                                             ###


### `class TImgTools extends AnyRef`                                         ###


--------------------------------------------------------------------------------
                                 Value Members
--------------------------------------------------------------------------------


### `object IJGlobal`                                                        ###

For keeping consistent settings for ImageJ, its path and plugin setups Created
by mader on 2/5/15.


### `object IJHistogram extends Serializable`                                ###


### `object IJResultsTable extends Serializable`                             ###


### `object ImagePlusIO extends Serializable`                                ###


### `object ParameterSweep`                                                  ###


### `object PortableImagePlus extends Serializable`                          ###


### `object SQLFunctions extends Serializable`                               ###

Created by mader on 1/25/16.


### `object scOps`                                                           ###

Tools for making previewing and exploring data in FIJI from Spark easy

