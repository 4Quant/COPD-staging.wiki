
#                          ch.fourquant.images.types                          #

```scala
package types
```


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `case class FullSQLImage(path: String, name: String, parent: String, fullpath: Array[String], width: Int, height: Int, slices: Int, image: PortableImagePlus) extends Product with Serializable` ###

A slightly more detailed structure

* path
  *
* name
  *
* parent
  *
* fullpath
  *
* width
  * the width
* height
  * the height
* slices
  * the number of slices (for 3d images)
* image
  * the portableimageplus structure


### `case class HistogramCC(bin_centers: Array[Double], bin_counts: Array[Int]) extends Product with Serializable` ###

If it has the same name, some scalac things get angry, probably a bug of some
sorts Error:scalac: error while loading ImageStatistics, illegal class file
dependency between 'object ImageStatistics' and 'class ImageStatistics'


### `class IJResultsTableUDT extends UserDefinedType[IJResultsTable]`        ###

the Sparksql user-defined type for the the ImageStatistics


### `class ImageStatisticsUDT extends UserDefinedType[ImageStatistics]`      ###

the Sparksql user-defined type for the the ImageStatistics


### `case class NamedSQLImage(sample: String, image: PortableImagePlus) extends Product with Serializable` ###

A very simple construction for storing named sql images


### `class PipUDT extends UserDefinedType[PortableImagePlus]`                ###

the Sparksql user-defined type for the the PortableImagePlus stores the pip as
the log (as plain text json) and the array the array is just an object which
will then be recognized by the array to imageplus conversion

