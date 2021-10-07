
# Kafka

## [What is Kafka](http://www.igfasouza.com/blog/what-is-kafka/)

Apache Kafka is a distributed publish-subscribe messaging system and a robust queue that can handle a high volume of data and enables you to pass messages from one end-point to another. Kafka is suitable for both offline and online message consumption. Kafka messages are persisted on the disk and replicated within the cluster to prevent data loss. Kafka is built on top of the ZooKeeper synchronization service. It integrates very well with Apache Storm and Spark for real-time streaming data analysis.

## Quickstart

```
docker pull confluentinc/cp-zookeeper
docker pull confluentinc/cp-kafka
docker network create kafka
docker run -d --network=kafka --name=zookeeper -p 2181:2181 -e ZOOKEEPER_CLIENT_PORT=2181 -e ZOOKEEPER_TICK_TIME=2000 confluentinc/cp-zookeeper
docker run -d --network=kafka --name=kafka -p 9092:9092 -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 -e KAFKA_BROKER_ID=2 confluentinc/cp-kafka
```

See for more docker-compose setup : https://github.com/wurstmeister/kafka-docker/wiki/Connectivity#kafka-connectivity

Learning Resources:
* [5 things every kafka developer should know/](https://www.confluent.io/blog/5-things-every-kafka-developer-should-know/)
* [A Deep Dive into Apache Kafka This is Event Streaming by Andrew Dunnings & Katherine Stanley](https://www.youtube.com/watch?v=X40EozwK75s)
* [Running Kafka in Kubernetes: a practical guide by Katherine Stanley](https://www.youtube.com/watch?v=aO2pv8W6oZU)
* [Thinking in Events: From Databases to Distributed Collaboration Software (ACM DEBS 2021)](https://www.youtube.com/watch?v=72W_VvFRqc0)

## [Kafka Connect Overview](https://medium.com/oracledevs/kafka-connect-a-complete-overview-c0ef403a70bd)

![](http://www.igfasouza.com/blog/wp-content/uploads/2020/04/kafka-connect-image.png)

Kafka Connect (or Connect API) is a framework to import/export data from/to other systems. The Connect framework itself executes so-called “connectors” that implement the actual logic to read/write data from other systems. The Connect API defines the programming interface that must be implemented to build a custom connector. Many open source and commercial connectors for popular data systems are available already. However, Apache Kafka itself does not include production-ready connectors.

For example;
Sometimes you need to process streams of data that are not in your Kafka cluster. These data may be located in a SQL database like SQL Server, MySQL or a simple CSV file. In order to process those data, you have to move them from your database to the Kafka cluster. To this end, you have some options and two of them are:

Create an application that reads data from your source storage system and produces them to Kafka cluster.
Or use Kafka Connect to move your data easily from the source storage system to your Kafka cluster.


## [Kafka Connect Concepts](https://docs.confluent.io/platform/current/connect/concepts.html)

* Connectors – the high-level abstraction that coordinates data streaming by managing tasks
* Tasks – the implementation of how data is copied to or from Kafka
* Workers – the running processes that execute connectors and tasks
* Converters – the code used to translate data between Connect and the system sending or receiving data
* Transforms – simple logic to alter each message produced by or sent to a connector
* Dead Letter Queue – how Connect handles connector errors

## Kafka and Kafka Connect deployment

You can use OSS with Kafka Connect in some ways.
* On-premise Kafka
* Docker
* OKE
* OCI

This is not an exhaustive list. (see: [How to install connector plugins in Kafka Connect](https://rmoff.net/2020/06/19/how-to-install-connector-plugins-in-kafka-connect/)

* [Example of Kafka Connect deployment](http://www.igfasouza.com/blog/kafka-connect/) 


# [[Kafka on Kubernetes]]

# [[Kafka - accessing from Python]]