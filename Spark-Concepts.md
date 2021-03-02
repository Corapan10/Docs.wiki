RDD: A Resilient Distributed Dataset (RDD), the basic abstraction in Spark. Represents an immutable, partitioned, a fault-tolerant collection of elements that can be operated on in parallel. 

Internally, each RDD is characterized by five main properties:

- A list of partitions => which may be computed on different nodes of the cluster => operated in parallel.
- A function for computing each split  <= function programing
- A list of dependencies on other RDDs =>linages => automatically recover from node failures (fault-tolerant)
- Optionally, a Partitioner for key-value RDDs (e.g. to say that the RDD is hash-partitioned) 
- Optionally, a list of preferred locations to compute each split on (e.g. block locations for an HDFS file) 


Users create RDDs in two ways: by loading an external dataset, or by distributing a collection of objects (e.g., a list or set) in their driver program.

RDDs support two types of operations: transformations and actions. (return types are different)
Transformations are operations on RDDs that return a new RDD, such as map() and filter().   -- transformations return RDDs
Actions are operations that return a result to the driver pro‐ gram or write it to storage, and kick off a computation, such as count() and first().  -- actions return some other data type(non-RDD).


