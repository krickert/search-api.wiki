```yaml
version: '3.8'

services:

  moto-glue:
    image: motoserver/moto:latest
    container_name: moto-glue
    command: -H 0.0.0.0
    ports:
      - "5000:5000"
    environment:
      - MOTO_SERVICE=glue
      - TEST_SERVER_MODE=true

  kafka:
    image: apache/kafka:3.7.2
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CLUSTER_ID: 'testcontainers'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    volumes:
      - kafka-data:/var/lib/kafka/data
  
  cruise-control:
    image: linkedin/cruise-control:latest
    container_name: cruise-control
    ports:
      - "9090:9090"
    environment:
      - BOOTSTRAP_SERVERS=kafka:9092
      - ZOOKEEPER_CONNECT=
      - METRIC_REPORTER_TOPIC=__CruiseControlMetrics
      - JMX_PORT=9999
      - JMX_HOST=kafka
    depends_on:
      - kafka

volumes:
  kafka-data:
```