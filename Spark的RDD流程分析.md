# what is RDD?
Resilient Distributed Dataset（RDD）,the basic abstraction in spark。Represent an immutable,partitioned collection of elements that can be operated in parallel.
Internally,each RDD is characterized by five main properties:
* A list of partitions
* A function for compute each split
* A list of dependencies on other RDD
* Optionally,a partitioner of key-value RDDS
* Optionally,a list of preferred locations to compute each split 
# source code of RDD
`abstract class RDD[T: ClassTag](
    @transient private var _sc: SparkContext,
    @transient private var deps: Seq[Dependency[_]]
  ) extends Serializable with Logging {` RDD is a abstract class.

