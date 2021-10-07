Kafka QuickStart:

```
docker pull confluentinc/cp-zookeeper
docker pull confluentinc/cp-kafka
docker network create kafka
docker run -d --network=kafka --name=zookeeper -p 2181:2181 -e ZOOKEEPER_CLIENT_PORT=2181 -e ZOOKEEPER_TICK_TIME=2000 confluentinc/cp-zookeeper
docker run -d --network=kafka --name=kafka -p 9092:9092 -e KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 -e KAFKA_BROKER_ID=2 confluentinc/cp-kafka
```


There are three Python libraries available for usage:

# `kafka-python` 

* [Kafka-Python](https://github.com/dpkp/kafka-python)— An open-source community-based library.

```
import certifi
import json
from kafka import KafkaProducer

topic = 'air-data'. # stream name
conf = {
    'bootstrap_servers': "cell-1.streaming.<OCI_REGION>.oci.oraclecloud.com:9092",
    'security_protocol': 'SASL_SSL',
    'ssl_cafile': certifi.where(),
    'sasl_mechanism': 'PLAIN',
    'sasl_plain_username': '', # '<OCI_tenancy_name>/<your_OCI_username>/<stream_pool_OCID>
    'sasl_plain_password': '', # <OCI_Token>
    'value_serializer': lambda x: json.dumps(x, default=str).encode('utf-8')
   }

producer = KafkaProducer(**conf)

# or on localhost:

producer = KafkaProducer('bootstrap_servers'='localhost:9092')
topic = 'my_topic'

for j in range(3):
    data = {'counter': j}
    x = producer.send(topic, value=data)
```

In another console run:

```
consumer = KafkaConsumer('my_topic', 'bootstrap_servers'='localhost:9092')
for msg in consumer:
  print(msg)
```


# `confluent-kafka-python`

* [Confluent Python Kafka](https://github.com/confluentinc/confluent-kafka-python):- It is offered by Confluent as a thin wrapper around [librdkafka](https://github.com/edenhill/librdkafka), hence it’s performance is better than the two.

Snippet from https://docs.oracle.com/en-us/iaas/Content/Streaming/Tasks/streaming-kafka-python-client-quickstart.htm

```
from confluent_kafka import Producer
import certifi

if __name__ == '__main__':
    topic = "air-data"
    conf = {
        'bootstrap.servers': "cell-1.streaming.eu-frankfurt-1.oci.oraclecloud.com:9092",
        'security.protocol': 'SASL_SSL',
        'ssl.ca.location': certifi.where(),
        'sasl.mechanism': 'PLAIN',
        'sasl.username': '', # '<OCI_tenancy_name>/<your_OCI_username>/<stream_pool_OCID>
        'sasl.password': '', # <OCI_Token>
    }
    # Create Producer instance
    producer = Producer(**conf)
    delivered_records = 0

    # Optional per-message on_delivery handler (triggered by poll() or flush())
    # when a message has been successfully delivered or permanently failed delivery after retries.
    def acked(err, msg):
        global delivered_records
        # """Delivery report handler called on successful or failed delivery of message """
        if err is not None:
            print('Failed to deliver message: {}'.format(err))
        else:
            delivered_records += 1
        print(
            "Produced record to topic {} partition [{}] @ offset {}".format(msg.topic(), msg.partition(), msg.offset()))

    for n in range(10):
        record_key = "messageKey" + str(n)
        record_value = "messageValue" + str(n)
        print("Producing record: {}\t{}".format(record_key, record_value))
        producer.produce(topic, key=record_key, value=record_value, on_delivery=acked)
        # p.poll() serves delivery reports (on_delivery) from previous produce() calls.
        producer.poll(0)

    producer.flush()
    print("{} messages were produced to topic {}!".format(delivered_records, topic))

```


# `pykafka`

* [PyKafka](https://github.com/Parsely/pykafka) — ⚠️  This library seems to be no longer maintained ⚠️  Was/is maintained by Parsly and it’s claimed to be a Pythonic API. Unlike Kafka-Python you can’t create dynamic topics.
