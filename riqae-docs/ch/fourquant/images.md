
#                             ch.fourquant.images                             #

```scala
package images
```

Add the implicit classes for automatically creating new tables based on images
Created by mader on 10/8/15.


--------------------------------------------------------------------------------
                                  Type Members
--------------------------------------------------------------------------------


### `case class AbstractImageRelation[A <: Product](baseRDD: () ⇒ RDD[(String, PortableImagePlus)], pipToProd: (String, PortableImagePlus) ⇒ A)(sqlContext: SQLContext)(implicit evidence$1: scala.reflect.api.JavaUniverse.TypeTag[A], evidence$2: ClassTag[A]) extends BaseRelation with TableScan with Serializable with Product` ###

This is a very basic implementation of the BaseRelation for Images.

* A
  * The type parameter allows for the exact specification of the table to be
    flexibly controlled based on what is needed and what other metadata is
    available
* baseRDD
  *
* pipToProd
  *
* sqlContext
  *


### `abstract class AbstractImageSource extends RelationProvider with CreatableRelationProvider` ###

Provides access to Image data from pure SQL statements (i.e. for users of the
JDBC server).


### `implicit class ImageContext extends Serializable`                       ###


### `case class SimpleImageRelation(baseRDD: () ⇒ RDD[(String, PortableImagePlus)])(sqlContext: SQLContext) extends BaseRelation with TableScan with Serializable with Product` ###


--------------------------------------------------------------------------------
                                 Value Members
--------------------------------------------------------------------------------


### `object AbstractImageSource extends Serializable`                        ###


### `package debug`                                                          ###


### `package types`                                                          ###

