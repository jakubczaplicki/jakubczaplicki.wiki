Apache Beam is an abstraction layer for stream processing systems like Apache Flink, Apache Spark (streaming), Apache Apex, and Apache Storm. 

Beam Developers CWiki:

* https://cwiki.apache.org/confluence/display/BEAM/Apache+Beam

Introduction videos:

* [Big Data Processing with Apache Beam Python | SciPy 2017 | Robert Bradshaw](https://www.youtube.com/watch?app=desktop&v=sle8QBPtLt4) - explains the story behind Beam
* [Streaming data processing pipelines with Apache Beam - PyCon APAC 2018](https://www.youtube.com/watch?v=I1JUtoDHFcg)

So far Beam is nothing more than a troublemaker:
* As of Sep 2021 Apache Beam Python library is not compatible with Python 3.9: [The Python SDK supports Python 3.6, 3.7, and 3.8.](https://beam.apache.org/get-started/quickstart-py/) 
* its portable runnners (e.g. SparkRunner) are not handling streaming
* it seems that Beam + kafka requires some magic to run in Docker container
* The PoC worked fine as it was using Google PubSub with DirectRunner (aka running tasks on the same machine as Beam itself - IIUC), but it seems to be annoyingly difficult to run it on anything else (in docker)
* [BEAM's Jira Kanban](https://issues.apache.org/jira/secure/RapidBoard.jspa?rapidView=325&projectKey=BEAM&view=detail) shows quite a few Beam+Kafka related issues

Apache Beam Alternatives & Comparisons
* https://stackshare.io/apache-beam


# Apache Beam and Kafka

* [Apache Beam KafkaIO Example](https://github.com/apache/beam/tree/master/sdks/python/apache_beam/examples/kafkataxi)
