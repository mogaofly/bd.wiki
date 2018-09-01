

# OLAP
### What's OLAP?
OLAP (Online Analytical Processing) allows business users to slice and dice data at will. Normally data in an organization is distributed in multiple data sources and are incompatible with each other.
### Why OLAP?
There are two sides of data: data to be used by application systems (transactional, operational) and data to be used by humans for decision making. Decision makers, analysts or just any other curious people would like to answer their questions quickly. The data in database systems are not stored in a way that the questions can be answered easily. OLAP is the technical and semantic bridge between the two ways of using the data.
### Why can an OLAP system answer the analytical queries swiftly or at least faster than operational system? 
The data in the analytical system are already modeled and prepared in a form closer to the typical questions:
> * Pre-aggregation – data are aggregated at different levels of granularity, such as monthly data, and stored. Questions like “what were the sales in January 2010” would not require any computation, just direct fetch of the answer. The data might be pre-aggregated at all levels and combinations of their properties (dimensions).
> * Multi-dimensional databases – data are stored in alternative kinds of faster structures.

# Impala
### What's Impala
A tool which we use to overcome the slowness of Hive Queries is what we call Impala. 
> It offers high-performance, low-latency SQL queries. Impala is the best option while we are dealing with medium sized datasets and we expect the real-time response from our queries. However, make sure Impala is available only in Hadoop distribution. 
### Why Impala is faster than HIVE?
Since MapReduce store intermediate results in the file system, it is very slow for real-time query processing.

Impala has its own execution engine that stores **the intermediate results in In-memory**. Therefore, when compared to other tools which use MapReduce its query execution is very fast.

# Resources
* [Impala Tutorial for Beginners | Impala Hadoop Tutorial](https://data-flair.training/blogs/impala-tutorial/)

