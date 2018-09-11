# ZOOKEEPER
### Challenges of Distributed Applications
A distributed application can run on multiple systems in a network at a given time (simultaneously). By using computing capabilities of all the system involved, complex and time-consuming tasks, which will take hours to complete by a non-distributed application (running in a single system) can be done in minutes with the help of a distributed application.
* **Race condition**: Sometimes there are two or more machines which are trying to perform a particular task, even when that task actually needs to be done only by a single machine at any given time.

* **Deadlock**: In order to complete indefinitely, two or more operations waiting for each other.

* **Inconsistency**: It means Partial failure of data.

### What's Zookeeper
A distributed coordination service which also helps to manage the large set of hosts is what we call ZooKeeper. Since managing and coordinating a service especially in a distributed environment is a complicated process, so ZooKeeper solves this problem 
> Originally, for accessing applications in an easy and robust manner, the ZooKeeper framework was originally built at “Yahoo!”. But after that for organizing services used by Hadoop, HBase, and other distributed frameworks, **Apache ZooKeeper became a standard**.

In addition, they can also support a large Hadoop cluster easily. To retrieve information, each client machine communicates with one of the servers. However, in past times most of the work required fixing the bugs at the time of implementation of distributed applications. Though we can say, these various difficulties in implementations are the main reason behind the creation of ZooKeeper. Because it keeps an eye on the synchronization as well as coordination across the cluster in a nutshell.

# Apache ZooKeeper Architecture



# Reference
https://data-flair.training/blogs/zookeeper-tutorial/