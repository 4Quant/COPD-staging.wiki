
#                    ch.fourquant.images.types.FullSQLImage                    #

```scala
case class FullSQLImage(path: String, name: String, parent: String, fullpath: Array[String], width: Int, height: Int, slices: Int, image: PortableImagePlus) extends Product with Serializable
```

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


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new FullSQLImage(sample: String, image: PortableImagePlus)`             ###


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


### `def finalize(): Unit`                                                   ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (classOf[java.lang.Throwable])


### `val fullpath: Array[String]`                                            ###


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `val height: Int`                                                        ###

the height


### `val image: PortableImagePlus`                                           ###

the portableimageplus structure


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `val name: String`                                                       ###


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `val parent: String`                                                     ###


### `val path: String`                                                       ###


### `val slices: Int`                                                        ###

the number of slices (for 3d images)


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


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


### `val width: Int`                                                         ###
the width
