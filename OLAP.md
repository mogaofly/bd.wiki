# OLAP
OLAP (Online Analytical Processing) allows business users to slice and dice data at will. Normally data in an organization is distributed in multiple data sources and are incompatible with each other.
### Why OLAP?
There are two sides of data: data to be used by application systems (transactional, operational) and data to be used by humans for decision making. Decision makers, analysts or just any other curious people would like to answer their questions quickly. The data in database systems are not stored in a way that the questions can be answered easily. OLAP is the technical and semantic bridge between the two ways of using the data.
### Why can an OLAP system answer the analytical queries swiftly than operational system? 
The data in the analytical system are already modeled and prepared in a form closer to the typical questions:
> * Pre-aggregation – data are aggregated at different levels of granularity, such as monthly data, and stored. Questions like “what were the sales in January 2010” would not require any computation, just direct fetch of the answer. The data might be pre-aggregated at all levels and combinations of their properties (dimensions).
> * Multi-dimensional databases – data are stored in alternative kinds of faster structures.

# Impala (Cloudera)
### What's Impala
A tool which we use to overcome the slowness of Hive Queries is what we call Impala. 
> It offers high-performance, low-latency SQL queries. Impala is the best option while we are dealing with medium sized datasets and we expect the real-time response from our queries. However, make sure Impala is available only in Hadoop distribution. 
### Why Impala is faster than HIVE?
Since MapReduce store intermediate results in the file system, it is very slow for real-time query processing.

Impala has its own execution engine that stores **the intermediate results in In-memory**. Therefore, when compared to other tools which use MapReduce its query execution is very fast.

# Presto (Facebook)
Presto is an open source distributed SQL query engine for running interactive analytic queries against data sources of all sizes ranging from gigabytes to petabytes. 

### Why Presto?
The motive behind the inception of Presto was to enable _interactive analytics_ and approaches the speed of commercial data warehouses with the power to scala size of organisations matching Facebook.Working with terabytes or petabytes of data, one is likely to use tools that interact with Hadoop and HDFS. Presto was designed as an alternative to tools that query HDFS using pipelines of MapReduce jobs such as Hive or Pig, but Presto is not limited to accessing HDFS. Presto can be and has been extended to operate over different kinds of data sources including traditional relational databases and other data sources such as Cassandra.
> **Interactive analytics**: These are often ad-hoc queries from low to very high complexity. Usually it is expected that they return results within seconds or minutes. However, they can also take much longer and are then candidate for distributed big data processes, so that results are precomputed and stored for interactive analytics. Interactive analytics go beyond standard tables to return results faster.


### How Presto works?
Presto is a distributed query engine that runs on a cluster of machines. A full setup includes a coordinator and multiple workers. Queries are submitted from a client such as the Presto CLI to the coordinator. The coordinator parses, analyses and plans the query execution, then distributes the processing to the workers.

![presto](https://github.com/mogaofly/bd/blob/master/src/bd/presto-overview.png)

### Capabilities of Presto
* Allow querying over data where it is residing like Hive, Cassandra, relational databases, or even proprietary data stores.
* Allowing a single Presto query to combine data from multiple sources.
* Faster response time, breaking the myth that “having fast analytics using an expensive commercial solution or using a slow free solution that requires excessive hardware.”


# Resources
* [Impala Tutorial for Beginners | Impala Hadoop Tutorial](https://data-flair.training/blogs/impala-tutorial/)

