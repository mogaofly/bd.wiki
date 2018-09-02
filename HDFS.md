# Hadoop Distributed File system – HDFS
HDFS is a Filesystem of Hadoop designed for storing very large files running on a cluster of commodity hardware. It is designed on principle of storage of less number of large files rather than the huge number of small files.

# HDFS Nodes
Hadoop works in master-slave fashion, HDFS also has 2 types of nodes that work in the same manner. There are namenode(s) and datanodes in the cluster.
### HDFS Master (Namenode)
Namenode regulates file access to the clients. It maintains and manages the slave nodes and assign tasks to them. Namenode executes file system namespace operations like opening, closing, and renaming files and directories. It should be deployed on **reliable hardware**.
### HDFS Slave (Datanode)
These slave nodes are the actual worker nodes which do the tasks and serve read and write requests from the file system’s clients. They also perform block creation, deletion, and replication upon instruction from the NameNode. **Once a block is written on a datanode, it replicates it to other datanode and process continues until the number of replicas mentioned is created (defalt HDFS replication factor is 3)**. Datanodes can be deployed on commodity Hardware and we need not deploy them on very reliable hardware.

# Hadoop HDFS Daemons
There are 2 daemons which run for HDFS for data storage:

* **Namenode**: This is the daemon that runs on all the masters. Name node stores metadata like filename, the number of blocks, number of replicas, a location of blocks, block IDs etc. This metadata is available in memory in the master for faster retrieval of data. In the local disk, a copy of metadata is available for persistence. So name node memory should be high as per the requirement.
* **Datanode**: This is the daemon that runs on the slave. These are actual worker nodes that store the data.

# Data storage in HDFS
Whenever any file has to be written in HDFS, it is **broken into small pieces of data known as blocks**. HDFS has a default block size of **128 MB** which can be increased as per the requirements. These blocks are stored in the cluster in distributed manner on different nodes. This provides a mechanism for MapReduce to process the data in parallel in the cluster.
![](https://github.com/mogaofly/bd/blob/master/src/bd/data-storage-in-hdfs-tutorial.png)

# Reference
* [A Complete Hadoop HDFS Overview](https://data-flair.training/blogs/hadoop-hdfs-tutorial/)