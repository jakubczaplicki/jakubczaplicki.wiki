

* [How to provision an instance and the first steps](https://blogs.oracle.com/developers/post/getting-started-with-oracle-streaming-service-oss)
* [Using Kafka APIs](https://docs.oracle.com/en-us/iaas/Content/Streaming/Tasks/kafkacompatibility_topic-Configuration.htm)
* [Using Kafka Connect](https://docs.oracle.com/en-us/iaas/Content/Streaming/Tasks/kafkacompatibility_topic-Kafka_Connect.htm)

# Kafka Docker and Kubernetes

* [Setting up Kafka and Zookeeper with macOS Docker Desktop](https://github.com/mgomesborges/kafka-docker)
* [Guide to Setting Up Apache Kafka Using Docker](https://www.baeldung.com/ops/kafka-docker-setup)
* [Running Kafka Broker in Docker](https://jaceklaskowski.gitbooks.io/apache-kafka/content/kafka-docker.html)
* 🍸 [Apache Kafka: Docker Container and examples in Python](https://towardsdatascience.com/kafka-docker-python-408baf0e1088)
* Docker images:
    * [Official Confluent Docker Base Image for Kafka Connect ](https://hub.docker.com/r/confluentinc/cp-kafka-connect)
    * [A simple docker image with both Kafka and Zookeeper.](https://hub.docker.com/r/spotify/kafka/)
* 🎥 [Running Kafka in Kubernetes: a practical guide by Katherine Stanley](https://www.youtube.com/watch?v=aO2pv8W6oZU) - an IBM developer talking about their project that runs on Kafka on Kubernetes. A very good talk on what to take into consideration when deploying Kafka (and Zookeeper) on K8s:  importance of liveness and readiness probes, insync replicas, rolling updates ; storage;  anti-affinity rules; accessing Kafka. She recommends https://strimzi.io/  Long story short: it's a complex topic (at least from my perspective). :exclamation:
* 🎥 [A Deep Dive into Apache Kafka This is Event Streaming by Andrew Dunnings & Katherine Stanley](https://www.youtube.com/watch?v=X40EozwK75s) - another very good and also very long (2 hours) talk (includes Kafka Connect).
* 🎥 [Building a Real-Time Streaming Platform with Oracle, Apache Kafka, and KSQL](https://www.youtube.com/watch?v=bc4wfzuCbAo).  Talks about some general concepts and then shows how to move data from Oracle db to Elasticsearch using Kafka and Kafka Connect. Rather average talk, but worth getting back once we get interested in Kafka Connect.
* 🎥 [Streaming data into Apache Beam with Kafka](https://www.youtube.com/watch?v=6J353ftY66Y) - a guy coding in Java. Only useful potentially is a docker-compose file he showed. I haven't focused much on this, as I was looking for something else.
* https://kafkasummit.io/

## OKE (Oracle Kubernetes Engine)

* [Getting Started with Apache Kafka and Kubernetes](https://www.confluent.io/blog/getting-started-apache-kafka-kubernetes/)
* [Recommendations for Deploying Apache Kafka on Kubernetes (whitepaper)](https://drive.google.com/file/d/1UaM1lMWzcqsqjN847_i9IA56mwUe1by_/view?usp=sharing)


# Other

* [This is a example of Kafka Connector to the openweathermap API.](https://github.com/igfasouza/openweathermap-connector-source)

