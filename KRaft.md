
It is now possible to run Apache Kafka without Apache ZooKeeper! We call this the Kafka Raft metadata mode, typically shortened to KRaft mode. KRaft is intended to be pronounced like craft (as in craftsmanship). It is currently PREVIEW AND SHOULD NOT BE USED IN PRODUCTION, but it is available for testing in the Kafka 3.0 release. See: [KRaft (aka KIP-500) mode Preview Release](https://github.com/apache/kafka/blob/trunk/config/kraft/README.md)

As of 21 Sep 2021: While KRaft is not yet recommended for production (list of known gaps), we have made many improvements to the KRaft metadata and APIs. Exactly-once and partition reassignment support are worth highlighting. We encourage you to check out KRaft's new features and to try it out in a development environment.


* [What's New in Apache Kafka 3.0.0](https://blogs.apache.org/kafka/entry/what-s-new-in-apache6)



