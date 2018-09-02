# HBASE
HBase is an open source, multidimensional, distributed, scalable and a NoSQL database written in Java. HBase runs on top of HDFS (Hadoop Distributed File System) and provides BigTable like capabilities to Hadoop.
* It provides compression, in-memory operations and Bloom filters (data structure which tells whether a value is present in a set or not) to fulfill the requirement of fast and random read-writes.
> A jet engine generates various types of data from different sensors like pressure sensor, temperature sensor, speed sensor, etc. which indicates the health of the engine. This is very useful to understand the problems and status of the flight. Continuous Engine Operations generates 500 GB data per flight and there are 300 thousand flights per day approximately. So, Engine Analytics applied to such data in near real time can be used to proactively diagnose problems and reduce unplanned downtime. This requires a distributed environment to store large amount of data with fast random reads and writes for real time processing.

# HBase Architecture
### HBase Data Model
In a column-oriented databases, all the column values are stored together like first column values will be stored together, then the second column values will be stored together and data in other columns are stored in a similar manner.
* When the amount of data is very huge, like in terms of petabytes or exabytes, we use column-oriented approach, because the data of a single column is stored together and can be accessed faster.
HBase tables has following components, shown in the image below:
![](https://github.com/mogaofly/bd/blob/master/src/bd/HBase-Table-HBase-Architecture-Edureka.png)
* **Tables**: Data is stored in a table format in HBase. But here tables are in column-oriented format.
* **Row Key**: Row keys are used to search records which make searches fast. You would be curious to know how? I will explain it in the architecture part moving ahead in this blog. 
* **Column Families**: Various columns are combined in a column family. These column families are stored together which makes the searching process faster because data belonging to same column family can be accessed together in a single seek.
* **Column Qualifiers**: Each column’s name is known as its column qualifier.
* **Cell**: Data is stored in cells. The data is dumped into cells which are specifically identified by rowkey and column qualifiers.
* **Timestamp**: Timestamp is a combination of date and time. Whenever data is stored, it is stored with its timestamp. This makes easy to search for a particular version of data.



# HBase VS HDFS
HDFS is a Java based distributed file system that allows you to store large data across multiple nodes in a Hadoop cluster. So, HDFS is an underlying storage system for storing the data in the distributed environment. HDFS is a file system, whereas HBase is a database (similar as NTFS and MySQL).

Both HDFS and HBase stores any kind of data (i.e. structured, semi-structured and unstructured) in a distributed environment.
* HBase provides **low latency** access to small amounts of data within large data sets while HDFS provides **high latency** operations.
* HBase supports random read and writes while HDFS supports WORM (Write once Read Many or Multiple times).
* HDFS is basically or primarily accessed through MapReduce jobs while HBase is accessed through shell commands, Java API, REST, Avro or Thrift API. 


# Reference
* [HBase Tutorials](https://www.edureka.co/blog/hbase-tutorial)
* [HBase Architecture](https://www.edureka.co/blog/hbase-architecture/)
* [HBase Tutorial: Facebook Messenger Case Study](https://www.edureka.co/blog/hbase-tutorial#facebook_messenger_case_study)
* [NoSQL Database and its types](https://www.edureka.co/blog/hbase-tutorial#nosql_databases)
