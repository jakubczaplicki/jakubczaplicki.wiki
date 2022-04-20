* https://github.com/obsidiandynamics/kafdrop
* https://github.com/obsidiandynamics/kafdrop#connecting-to-a-secure-broker
* https://hub.docker.com/r/obsidiandynamics/kafdrop

```
  kafdrop:
    image: obsidiandynamics/kafdrop:latest
    depends_on:
      - kafka
    ports:
      - 9000:9000
    environment:
      KAFKA_BROKERCONNECT: kafka:9092
      SERVER_SERVLET_CONTEXTPATH: "/"
    networks:
      - kafka
```