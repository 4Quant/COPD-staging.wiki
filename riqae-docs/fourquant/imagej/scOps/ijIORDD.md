
#                        fourquant.imagej.scOps.ijIORDD                        #

```scala
implicit class ijIORDD[A, B <: PortableImagePlus] extends AnyRef
```

The IO operations for an ImageJ based RDD object

* A
  * the type of the key (usually string or path, can also contain identifiers)
* B
  * portableimageplus or a subclass


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new ijIORDD(inRDD: RDD[(A, B)])(implicit arg0: ClassTag[A], arg1: ClassTag[B])` ###

* inRDD
  * the RDD containing the images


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


### `def saveImage(suffix: String, path: String = "")(implicit fs: ImageJSettings): Unit` ###

The command to save images (if path does not contain a url hdfs://, s3://,
http://) the file is saved using the saveImagesLocal where the path will be
prepended (best if it is empty)

* suffix
  * the suffix to append so imagej knows the filetype
* path
  * the path to prepend (if needed)

* Note
  * if (A) contains an hadoop path this save will not work since all the files
    have to be in the same path, path must contain and ending seperator for
    local operation


### `def saveImages(path: String, newSuffix: String)(implicit fs: ImageJSettings): Unit` ###

Save images in a hadoop style using a directory with subnames (part-0000...),

* path
  * the folder to write the images too
* newSuffix
  * the suffix (for writing the correct filetype

* Attributes
  * protected[fourquant.imagej]
* Note
  * it is recommended to use saveImageLocal for most cases, these files have no
    extension so the filenames/ metadata should be stored elsewhere


### `def saveImagesLocal(suffix: String)(implicit fs: ImageJSettings): Unit` ###

Saves the images locally using ImageJ

* suffix
  * text to add to the existing path

* Attributes
  * protected[fourquant.imagej]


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

