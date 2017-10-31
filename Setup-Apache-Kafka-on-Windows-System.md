Here, I am going to show how to set apache kafka on windows machine. Before starting let understand the basic terminology about Apache kafka.

**Kafka-**
Kafka is a distributed messaging system providing fast, highly scalable and redundant messaging through a publish-subscribe pattern for building a real-time data pipelines and streaming applications.

![](http://blog.surajnayak.com/content/images/2017/03/111.png)

* A stream of messages belonging to the same type is defined as a Topic and it is a category or feed name to which records are published
* A Producer can be anyone who can produce messages to a Topic in Kafka.
* A set of servers where the publishes messages are stored, called Brokers or [Apche Kafka](https://mindmajix.com/apache-kafka-training) Cluster.
* A Consumer can subscribe to one or more Topics and consume the published Messages by pulling data from the Brokers.

**Environment versions**
Windows 10 
Apache kafka_2.11-0.10.1.0

kafka_2.11-0.10.1.0.tgz

Explore the kafka directory and go to the config directory

![](http://blog.surajnayak.com/content/images/2017/03/2-dir-list.png)

**Change the server.properties and zookeeper.properties**

Change the log file location property in server.properties file 
Ex - D:\kafka\kafka_2.11-0.10.1.0\config\server.properties

![](http://blog.surajnayak.com/content/images/2017/03/a.png)

Change the data directory location property in zookeeper.properties file 
Ex - D:\kafka\kafka_2.11-0.10.1.0\config\zookeeper.properties

![](http://blog.surajnayak.com/content/images/2017/03/4.png)

Check the list of windows batch files 
Ex - :\kafka\kafka_2.11-0.10.1.0\bin\windows

![](http://blog.surajnayak.com/content/images/2017/03/5.png)

**Start the zookeeper server**

D:\kafka\kafka_2.11-0.10.1.0\bin\windows\zookeeper-server-start.bat ..\..\config\zookeeper.properties

![](http://blog.surajnayak.com/content/images/2017/03/6.png)

![](http://blog.surajnayak.com/content/images/2017/03/7.png)

**Start the Kafka Broker**

D:\kafka\kafka_2.11-0.10.1.0\bin\windows\kafka-server-start.bat ..\..\config\server.properties

![](http://blog.surajnayak.com/content/images/2017/03/8.png)

![](http://blog.surajnayak.com/content/images/2017/03/9.png)

**Create the Topic**

kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic DemoTopic 

![](http://blog.surajnayak.com/content/images/2017/03/10.png)

**Check the List the Topics**

kafka-topics.bat --list --zookeeper localhost:2181

![](http://blog.surajnayak.com/content/images/2017/03/11.png)

Interactively and real-timely testing

1- Start the Producer

kafka-console-producer.bat --broker-list localhost:9092 --topic DemoTopic 
![](http://blog.surajnayak.com/content/images/2017/03/12.png)

2- Start the Consumer

kafka-console-consumer.bat --zookeeper localhost:2181 --topic DemoTopic 
![](http://blog.surajnayak.com/content/images/2017/03/14.png)

Hope you are able to setup apache kafka on windows machine
