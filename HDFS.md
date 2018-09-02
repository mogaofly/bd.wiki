# Hadoop Distributed File system – HDFS
HDFS is a Filesystem of Hadoop designed for storing very large files running on a cluster of commodity hardware. It is designed on principle of storage of less number of large files rather than the huge number of small files.

# HDFS Nodes
Hadoop works in master-slave fashion, HDFS also has 2 types of nodes that work in the same manner. There are namenode(s) and datanodes in the cluster.
### HDFS Master (Namenode)
Namenode regulates file access to the clients. It maintains and manages the slave nodes and assign tasks to them. Namenode executes file system namespace operations like opening, closing, and renaming files and directories. It should be deployed on **reliable hardware**.
### HDFS Slave (Datanode)
These slave nodes are the actual worker nodes which do the tasks and serve read and write requests from the file system’s clients. They also perform block creation, deletion, and replication upon instruction from the NameNode. Datanodes can be deployed on commodity Hardware and we need not deploy them on very reliable hardware.
> Once a block is written on a datanode, it replicates it to other datanode and process continues until the number of replicas mentioned is created (defalt HDFS replication factor is 3)
###  Hadoop HDFS Daemons
There are 2 daemons which run for HDFS for data storage:

* **Namenode**: This is the daemon that runs on all the masters. Name node stores metadata like filename, the number of blocks, number of replicas, a location of blocks, block IDs etc. This metadata is available in memory in the master for faster retrieval of data. In the local disk, a copy of metadata is available for persistence. So name node memory should be high as per the requirement.
* **Datanode**: This is the daemon that runs on the slave. These are actual worker nodes that store the data.

# Data storage in HDFS
Whenever any file has to be written in HDFS, it is **broken into small pieces of data known as blocks**. HDFS has a default block size of **128 MB** which can be increased as per the requirements. These blocks are stored in the cluster in distributed manner on different nodes. This provides a mechanism for MapReduce to process the data in parallel in the cluster.
![](https://github.com/mogaofly/bd/blob/master/src/bd/data-storage-in-hdfs-tutorial.png)
> A Large file is split into n number of small blocks. These blocks are stored at different nodes in the cluster in a distributed manner. Each block is replicated and stored across different nodes in the cluster.

### Rack Awareness in Hadoop HDFS
Hadoop runs on a cluster of computers which are commonly spread across many racks. NameNode places replicas of a block on multiple racks for improved fault tolerance. NameNode tries to place at least one replica of a block in each rack, so that if a complete rack goes down then also system will be highly available Optimizing replica placement distinguishes HDFS from most other distributed file systems.

# HDFS Architecture
There is a single namenode which stores metadata and there are multiple datanodes which do actual storage work. Nodes are arranged in racks and Replicas of data blocks are stored on different racks in the cluster to provide fault tolerance.
* Namenode stores metadata and datanode which stores actual data. The client interacts with namenode for any task to be performed as namenode is the centerpiece in the cluster.
* There are several datanodes in the cluster which store HDFS data in the local disk. Datanode sends a `heartbeat` message to namenode periodically to indicate that it is alive. Also, it replicates data to other datanode as per the replication factor.
![](https://github.com/mogaofly/bd/blob/master/src/bd/Hadoop-HDFS-architecture-tutorial.png)

# Hadoop HDFS Operations
In Hadoop, we need to interact with the file system either by programming or by [command line interface (CLI)](http://data-flair.training/blogs/interact-hadoop-hdfs-commands-perform-operations/). Hadoop Distributed File System is having lot many similarities with Linux file system. So we can do almost all the operation we can do with a local file system like create a directory, copy the file, change permissions etc.

### HDFS Read Operation
Whenever a client wants to read any file from HDFS, the client needs to interact with namenode. Namenode specifies the address or the location of the slaves where data is stored. The client will interact with the specified data nodes and read the data from there. For security/authentication purpose, namenode provides token to the client which it shows to the data node for reading the file.
![](https://github.com/mogaofly/bd/blob/master/src/bd/Data-Read-Mechanism-in-HDFS.gif)

### HDFS Write Operation
As seen while reading a file, the client needs to interact with Namenode. Similarly for writing a file also client needs to interact with namenode. Hence, Namenode provides the address of the slaves on which data has to be written by the client.

Once the client finishes writing the block, the slave starts replicating the block into another slave which then copies the block to the third slave. This is the case when default replication factor of 3 is used. After required replication is created, it sends a final acknowledgment to the client. Hence, the authentication process is similar as seen in the read section.
![](https://github.com/mogaofly/bd/blob/master/src/bd/Data-Write-Mechanism-in-HDFS.gif)

# Reference
* [Hadoop HDFS Overview](https://data-flair.training/blogs/hadoop-hdfs-tutorial/)