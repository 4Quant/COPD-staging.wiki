
fourquant.imagej.SQLFunctions
udfs
object udfs extends Serializable
The collection of functions added to SQL for dealing with ImageJ functionality. This is made so there will automatically be a documented list of them.
Note
TODO add analyze particles
,
TODO add some io and other useful operations here
Linear Supertypes

OrderingAlphabeticBy inheritance
Inherited
udfsSerializableSerializableAnyRefAny
Hide AllShow all Learn more about member selection
VisibilityPublicAll
Value Members
def
hist(s: PortableImagePlus): HistogramCC
Calculate the histogram of the given image using an automatically determined bin collection
def
hist3(s: PortableImagePlus, minVal: Double, maxVal: Double, bins: Int): HistogramCC
Calculate a histgram with a fixed bin set on the current image
def
hist_compare(s1: PortableImagePlus, s2: PortableImagePlus): Double
Compare the histogram of two images by bin-wise differences
def
mean(s: PortableImagePlus): Double
Calculate the mean of an image
def
run(s: PortableImagePlus, cmd: String): PortableImagePlus
Run a plugin without arguments on a given image
def
run2(s: PortableImagePlus, cmd: String, args: String): PortableImagePlus
Run's an imagej plugin (macro style) on an image with arguments
def
runtable(s: PortableImagePlus, cmd: String, args: String): IJResultsTable
Run a function on an image and return the ResultsTable
def
scale(s: PortableImagePlus, scFactor: Double): PortableImagePlus
Scale the image by a factor
def
shape(s: PortableImagePlus): String
Run a shape (component-labeling based) on the image
def
stats(s: PortableImagePlus): ImageStatistics
Get the statistics of the current image
def
subtract(s: PortableImagePlus, t: PortableImagePlus): PortableImagePlus
Calculates the absolute difference between two images
