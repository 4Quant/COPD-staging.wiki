
#                      org.apache.spark.rdd.BinaryFileRDD                      #

```scala
class BinaryFileRDD[T] extends NewHadoopRDD[String, T]
```

Version from latest spark version

* T
  *


--------------------------------------------------------------------------------
                            Deprecated Value Members
--------------------------------------------------------------------------------


### `def filterWith[A](constructA: (Int) ⇒ A)(p: ((String, T), A) ⇒ Boolean): RDD[(String, T)]` ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0.0)_ use mapPartitionsWithIndex and filter


### `def flatMapWith[A, U](constructA: (Int) ⇒ A, preservesPartitioning: Boolean)(f: ((String, T), A) ⇒ Seq[U])(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0.0)_ use mapPartitionsWithIndex and flatMap


### `def foreachWith[A](constructA: (Int) ⇒ A)(f: ((String, T), A) ⇒ Unit): Unit` ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0.0)_ use mapPartitionsWithIndex and foreach


### `def mapPartitionsWithContext[U](f: (TaskContext, Iterator[(String, T)]) ⇒ Iterator[U], preservesPartitioning: Boolean)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD
* Annotations
  * @DeveloperApi () @deprecated
* Deprecated
  * _(Since version 1.2.0)_ use TaskContext.get


### `def mapPartitionsWithSplit[U](f: (Int, Iterator[(String, T)]) ⇒ Iterator[U], preservesPartitioning: Boolean)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 0.7.0)_ use mapPartitionsWithIndex


### `def mapWith[A, U](constructA: (Int) ⇒ A, preservesPartitioning: Boolean)(f: ((String, T), A) ⇒ U)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0.0)_ use mapPartitionsWithIndex


### `def toArray(): Array[(String, T)]`                                      ###

* Definition Classes
  * RDD
* Annotations
  * @deprecated
* Deprecated
  * _(Since version 1.0.0)_ use collect


--------------------------------------------------------------------------------
                             Instance Constructors
--------------------------------------------------------------------------------


### `new BinaryFileRDD(sc: SparkContext, inputFormatClass: Class[_ <: StreamFileInputFormat[T]], keyClass: Class[String], valueClass: Class[T], conf: Configuration, minPartitions: Int)` ###

* sc
  *
* inputFormatClass
  *
* keyClass
  *
* valueClass
  *
* conf
  *
* minPartitions
  *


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


### `def ++(other: RDD[(String, T)]): RDD[(String, T)]`                      ###

* Definition Classes
  * RDD


### `final def ==(arg0: Any): Boolean`                                       ###

* Definition Classes
  * Any


### `final def ==(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def aggregate[U](zeroValue: U)(seqOp: (U, (String, T)) ⇒ U, combOp: (U, U) ⇒ U)(implicit arg0: ClassTag[U]): U` ###

* Definition Classes
  * RDD


### `final def asInstanceOf[T0]: T0`                                         ###

* Definition Classes
  * Any


### `def cache(): BinaryFileRDD.this.type`                                   ###

* Definition Classes
  * RDD


### `def cartesian[U](other: RDD[U])(implicit arg0: ClassTag[U]): RDD[((String, T), U)]` ###

* Definition Classes
  * RDD


### `def checkpoint(): Unit`                                                 ###

* Definition Classes
  * RDD


### `def clearDependencies(): Unit`                                          ###

* Attributes
  * protected
* Definition Classes
  * RDD


### `def clone(): AnyRef`                                                    ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (...)


### `def coalesce(numPartitions: Int, shuffle: Boolean)(implicit ord: Ordering[(String, T)]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def collect(): Array[(String, T)]`                                      ###

* Definition Classes
  * RDD


### `def collect[U](f: PartialFunction[(String, T), U])(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD


### `def compute(theSplit: Partition, context: TaskContext): InterruptibleIterator[(String, T)]` ###

* Definition Classes
  * NewHadoopRDD → RDD


### `def context: SparkContext`                                              ###

* Definition Classes
  * RDD


### `def count(): Long`                                                      ###

* Definition Classes
  * RDD


### `def countApprox(timeout: Long, confidence: Double): PartialResult[BoundedDouble]` ###

* Definition Classes
  * RDD
* Annotations
  * @Experimental ()


### `def countApproxDistinct(relativeSD: Double): Long`                      ###

* Definition Classes
  * RDD


### `def countApproxDistinct(p: Int, sp: Int): Long`                         ###

* Definition Classes
  * RDD
* Annotations
  * @Experimental ()


### `def countByValue()(implicit ord: Ordering[(String, T)]): Map[(String, T), Long]` ###

* Definition Classes
  * RDD


### `def countByValueApprox(timeout: Long, confidence: Double)(implicit ord: Ordering[(String, T)]): PartialResult[Map[(String, T), BoundedDouble]]` ###

* Definition Classes
  * RDD
* Annotations
  * @Experimental ()


### `final def dependencies: Seq[Dependency[_]]`                             ###

* Definition Classes
  * RDD


### `def distinct(): RDD[(String, T)]`                                       ###

* Definition Classes
  * RDD


### `def distinct(numPartitions: Int)(implicit ord: Ordering[(String, T)]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `final def eq(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def equals(arg0: Any): Boolean`                                         ###

* Definition Classes
  * AnyRef → Any


### `def filter(f: ((String, T)) ⇒ Boolean): RDD[(String, T)]`               ###

* Definition Classes
  * RDD


### `def finalize(): Unit`                                                   ###

* Attributes
  * protected[java.lang]
* Definition Classes
  * AnyRef
* Annotations
  * @throws (classOf[java.lang.Throwable])


### `def first(): (String, T)`                                               ###

* Definition Classes
  * RDD


### `def firstParent[U](implicit arg0: ClassTag[U]): RDD[U]`                 ###

* Attributes
  * protected[org.apache.spark]
* Definition Classes
  * RDD


### `def flatMap[U](f: ((String, T)) ⇒ TraversableOnce[U])(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD


### `def fold(zeroValue: (String, T))(op: ((String, T), (String, T)) ⇒ (String, T)): (String, T)` ###

* Definition Classes
  * RDD


### `def foreach(f: ((String, T)) ⇒ Unit): Unit`                             ###

* Definition Classes
  * RDD


### `def foreachPartition(f: (Iterator[(String, T)]) ⇒ Unit): Unit`          ###

* Definition Classes
  * RDD


### `def getCheckpointFile: Option[String]`                                  ###

* Definition Classes
  * RDD


### `final def getClass(): Class[_]`                                         ###

* Definition Classes
  * AnyRef → Any


### `def getConf: Configuration`                                             ###

* Definition Classes
  * NewHadoopRDD


### `def getDependencies: Seq[Dependency[_]]`                                ###

* Attributes
  * protected
* Definition Classes
  * RDD


### `def getPartitions: Array[Partition]`                                    ###

* Definition Classes
  * BinaryFileRDD → NewHadoopRDD → RDD


### `def getPreferredLocations(hsplit: Partition): Seq[String]`              ###

* Definition Classes
  * NewHadoopRDD → RDD


### `def getStorageLevel: StorageLevel`                                      ###

* Definition Classes
  * RDD


### `def glom(): RDD[Array[(String, T)]]`                                    ###

* Definition Classes
  * RDD


### `def groupBy[K](f: ((String, T)) ⇒ K)(implicit kt: ClassTag[K]): RDD[(K, Iterable[(String, T)])]` ###

* Definition Classes
  * RDD


### `def groupBy[K](f: ((String, T)) ⇒ K, numPartitions: Int)(implicit kt: ClassTag[K]): RDD[(K, Iterable[(String, T)])]` ###

* Definition Classes
  * RDD


### `def groupBy[K](f: ((String, T)) ⇒ K, p: Partitioner)(implicit kt: ClassTag[K], ord: Ordering[K]): RDD[(K, Iterable[(String, T)])]` ###

* Definition Classes
  * RDD


### `def hashCode(): Int`                                                    ###

* Definition Classes
  * AnyRef → Any


### `val id: Int`                                                            ###

* Definition Classes
  * RDD


### `def intersection(other: RDD[(String, T)]): RDD[(String, T)]`            ###

* Definition Classes
  * RDD


### `def intersection(other: RDD[(String, T)], numPartitions: Int): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def intersection(other: RDD[(String, T)], partitioner: Partitioner)(implicit ord: Ordering[(String, T)]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def isCheckpointed: Boolean`                                            ###

* Definition Classes
  * RDD


### `def isEmpty(): Boolean`                                                 ###

* Definition Classes
  * RDD


### `final def isInstanceOf[T0]: Boolean`                                    ###

* Definition Classes
  * Any


### `def isTraceEnabled(): Boolean`                                          ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `final def iterator(split: Partition, context: TaskContext): Iterator[(String, T)]` ###

* Definition Classes
  * RDD


### `val jobId: JobID`                                                       ###

* Attributes
  * protected
* Definition Classes
  * NewHadoopRDD


### `def keyBy[K](f: ((String, T)) ⇒ K): RDD[(K, (String, T))]`              ###

* Definition Classes
  * RDD


### `def log: Logger`                                                        ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logDebug(msg: ⇒ String): Unit`                                      ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logDebug(msg: ⇒ String, throwable: Throwable): Unit`                ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logError(msg: ⇒ String): Unit`                                      ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logError(msg: ⇒ String, throwable: Throwable): Unit`                ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logInfo(msg: ⇒ String): Unit`                                       ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logInfo(msg: ⇒ String, throwable: Throwable): Unit`                 ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logName: String`                                                    ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logTrace(msg: ⇒ String): Unit`                                      ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logTrace(msg: ⇒ String, throwable: Throwable): Unit`                ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logWarning(msg: ⇒ String): Unit`                                    ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def logWarning(msg: ⇒ String, throwable: Throwable): Unit`              ###

* Attributes
  * protected
* Definition Classes
  * Logging


### `def mapPartitionsWithIndex[U](f: (Int, Iterator[(String, T)]) ⇒ Iterator[U], preservesPartitioning: Boolean)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD


### `def mapPartitionsWithInputSplit[U](f: (InputSplit, Iterator[(String, T)]) ⇒ Iterator[U], preservesPartitioning: Boolean)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * NewHadoopRDD
* Annotations
  * @DeveloperApi ()


### `def mapPartitions[U](f: (Iterator[(String, T)]) ⇒ Iterator[U], preservesPartitioning: Boolean)(implicit arg0: ClassTag[U]): RDD[U]` ###

* Definition Classes
  * RDD


### `def map[U](f: ((String, T)) ⇒ U)(implicit arg0: ClassTag[U]): RDD[U]`   ###

* Definition Classes
  * RDD


### `def max()(implicit ord: Ordering[(String, T)]): (String, T)`            ###

* Definition Classes
  * RDD


### `def min()(implicit ord: Ordering[(String, T)]): (String, T)`            ###

* Definition Classes
  * RDD


### `var name: String`                                                       ###

* Definition Classes
  * RDD


### `final def ne(arg0: AnyRef): Boolean`                                    ###

* Definition Classes
  * AnyRef


### `def newJobContext(conf: Configuration, jobId: JobID): JobContext`       ###

* Definition Classes
  * SparkHadoopMapReduceUtil


### `def newTaskAttemptContext(conf: Configuration, attemptId: TaskAttemptID): TaskAttemptContext` ###

* Definition Classes
  * SparkHadoopMapReduceUtil


### `def newTaskAttemptID(jtIdentifier: String, jobId: Int, isMap: Boolean, taskId: Int, attemptId: Int): TaskAttemptID` ###

* Definition Classes
  * SparkHadoopMapReduceUtil


### `final def notify(): Unit`                                               ###

* Definition Classes
  * AnyRef


### `final def notifyAll(): Unit`                                            ###

* Definition Classes
  * AnyRef


### `def parent[U](j: Int)(implicit arg0: ClassTag[U]): RDD[U]`              ###

* Attributes
  * protected[org.apache.spark]
* Definition Classes
  * RDD


### `val partitioner: Option[Partitioner]`                                   ###

* Definition Classes
  * RDD


### `final def partitions: Array[Partition]`                                 ###

* Definition Classes
  * RDD


### `def persist(): BinaryFileRDD.this.type`                                 ###

* Definition Classes
  * RDD


### `def persist(storageLevel: StorageLevel): BinaryFileRDD.this.type`       ###

* Definition Classes
  * NewHadoopRDD → RDD


### `def pipe(command: Seq[String], env: Map[String, String], printPipeContext: ((String) ⇒ Unit) ⇒ Unit, printRDDElement: ((String, T), (String) ⇒ Unit) ⇒ Unit, separateWorkingDir: Boolean): RDD[String]` ###

* Definition Classes
  * RDD


### `def pipe(command: String): RDD[String]`                                 ###

* Definition Classes
  * RDD


### `def pipe(command: String, env: Map[String, String]): RDD[String]`       ###

* Definition Classes
  * RDD


### `final def preferredLocations(split: Partition): Seq[String]`            ###

* Definition Classes
  * RDD


### `def randomSplit(weights: Array[Double], seed: Long): Array[RDD[(String, T)]]` ###

* Definition Classes
  * RDD


### `def reduce(f: ((String, T), (String, T)) ⇒ (String, T)): (String, T)`   ###

* Definition Classes
  * RDD


### `def repartition(numPartitions: Int)(implicit ord: Ordering[(String, T)]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def sample(withReplacement: Boolean, fraction: Double, seed: Long): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def saveAsObjectFile(path: String): Unit`                               ###

* Definition Classes
  * RDD


### `def saveAsTextFile(path: String): Unit`                                 ###

* Definition Classes
  * RDD


### `def saveAsTextFile(path: String, codec: Class[_ <: CompressionCodec]): Unit` ###

* Definition Classes
  * RDD


### `def setName(_name: String): BinaryFileRDD.this.type`                    ###

* Definition Classes
  * RDD


### `def sortBy[K](f: ((String, T)) ⇒ K, ascending: Boolean, numPartitions: Int)(implicit ord: Ordering[K], ctag: ClassTag[K]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def sparkContext: SparkContext`                                         ###

* Definition Classes
  * RDD


### `def subtract(other: RDD[(String, T)]): RDD[(String, T)]`                ###

* Definition Classes
  * RDD


### `def subtract(other: RDD[(String, T)], numPartitions: Int): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `def subtract(other: RDD[(String, T)], p: Partitioner)(implicit ord: Ordering[(String, T)]): RDD[(String, T)]` ###

* Definition Classes
  * RDD


### `final def synchronized[T0](arg0: ⇒ T0): T0`                             ###

* Definition Classes
  * AnyRef


### `def take(num: Int): Array[(String, T)]`                                 ###

* Definition Classes
  * RDD


### `def takeOrdered(num: Int)(implicit ord: Ordering[(String, T)]): Array[(String, T)]` ###

* Definition Classes
  * RDD


### `def takeSample(withReplacement: Boolean, num: Int, seed: Long): Array[(String, T)]` ###

* Definition Classes
  * RDD


### `def toDebugString: String`                                              ###

* Definition Classes
  * RDD


### `def toJavaRDD(): JavaRDD[(String, T)]`                                  ###

* Definition Classes
  * RDD


### `def toLocalIterator: Iterator[(String, T)]`                             ###

* Definition Classes
  * RDD


### `def toString(): String`                                                 ###

* Definition Classes
  * RDD → AnyRef → Any


### `def top(num: Int)(implicit ord: Ordering[(String, T)]): Array[(String, T)]` ###

* Definition Classes
  * RDD


### `def treeAggregate[U](zeroValue: U)(seqOp: (U, (String, T)) ⇒ U, combOp: (U, U) ⇒ U, depth: Int)(implicit arg0: ClassTag[U]): U` ###

* Definition Classes
  * RDD


### `def treeReduce(f: ((String, T), (String, T)) ⇒ (String, T), depth: Int): (String, T)` ###

* Definition Classes
  * RDD


### `def union(other: RDD[(String, T)]): RDD[(String, T)]`                   ###

* Definition Classes
  * RDD


### `def unpersist(blocking: Boolean): BinaryFileRDD.this.type`              ###

* Definition Classes
  * RDD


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


### `def zipPartitions[B, C, D, V](rdd2: RDD[B], rdd3: RDD[C], rdd4: RDD[D])(f: (Iterator[(String, T)], Iterator[B], Iterator[C], Iterator[D]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[C], arg2: ClassTag[D], arg3: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipPartitions[B, C, D, V](rdd2: RDD[B], rdd3: RDD[C], rdd4: RDD[D], preservesPartitioning: Boolean)(f: (Iterator[(String, T)], Iterator[B], Iterator[C], Iterator[D]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[C], arg2: ClassTag[D], arg3: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipPartitions[B, C, V](rdd2: RDD[B], rdd3: RDD[C])(f: (Iterator[(String, T)], Iterator[B], Iterator[C]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[C], arg2: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipPartitions[B, C, V](rdd2: RDD[B], rdd3: RDD[C], preservesPartitioning: Boolean)(f: (Iterator[(String, T)], Iterator[B], Iterator[C]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[C], arg2: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipPartitions[B, V](rdd2: RDD[B])(f: (Iterator[(String, T)], Iterator[B]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipPartitions[B, V](rdd2: RDD[B], preservesPartitioning: Boolean)(f: (Iterator[(String, T)], Iterator[B]) ⇒ Iterator[V])(implicit arg0: ClassTag[B], arg1: ClassTag[V]): RDD[V]` ###

* Definition Classes
  * RDD


### `def zipWithIndex(): RDD[((String, T), Long)]`                           ###

* Definition Classes
  * RDD


### `def zipWithUniqueId(): RDD[((String, T), Long)]`                        ###

* Definition Classes
  * RDD


### `def zip[U](other: RDD[U])(implicit arg0: ClassTag[U]): RDD[((String, T), U)]` ###

* Definition Classes
  * RDD

