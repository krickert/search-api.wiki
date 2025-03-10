```yaml

services:
  moto-glue:
    image: motoserver/moto:latest
    container_name: moto-glue
    command: -H 0.0.0.0
    ports:
      - "5001:5000"  # Changed host port to 5001
    environment:
      - MOTO_SERVICE=glue
      - TEST_SERVER_MODE=true
  kafka:
    image: apache/kafka:3.7.2
    container_name: kafka
    ports:
      - "9092:9092"
      - "9094:9094"  # Expose a separate port for local clients
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,LOCALHOST:PLAINTEXT
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093,LOCALHOST://0.0.0.0:9094
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092,LOCALHOST://localhost:9094
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CLUSTER_ID: 'testcontainers'
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    volumes:
      - kafka-data:/var/lib/kafka/data

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    container_name: kafka-ui
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka

  zookeeper:
    image: zookeeper:3.9
    ports:
      - "2181:2181"
    volumes:
      - zk-data:/data
      - zk-datalog:/datalog

  solr:
    image: solr:9.8
    depends_on:
      - zookeeper
    ports:
      - "8983:8983"
    environment:
      - ZK_HOST=zookeeper:2181
      - SOLR_PID_DIR=/var/solr
      - SOLR_HOME=/var/solr/data
    volumes:
      - solr-data:/var/solr/data
      - solr-var:/var/solr
    command: [ "solr-precreate", "dummy-collection", "/opt/solr/server/solr/mycores" ]

volumes:
  kafka-data:
  zk-data:
  zk-datalog:
  solr-data:
  solr-var:

```

<html><head></head><body><p>You have two options to resolve this issue while keeping both <strong>Kafka UI</strong> and your <strong>Kafka clients</strong> (running on localhost) functional:</p>
<hr>
<h3><strong>Option 1: Configure Kafka with Multiple Advertised Listeners</strong></h3>
<p>This allows <strong>Kafka UI (inside Docker)</strong> and <strong>your Kafka client (on localhost)</strong> to connect to Kafka simultaneously.</p>
<h4><strong>Modify <code inline="">docker-compose.yml</code> for Kafka</strong></h4>
<p>Replace:</p>
<pre><code class="language-yaml">KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
</code></pre>
<p>With:</p>
<pre><code class="language-yaml">KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092,LOCALHOST://localhost:9094
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,LOCALHOST:PLAINTEXT
KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093,LOCALHOST://0.0.0.0:9094
KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
</code></pre>
<h4><strong>Explanation</strong></h4>
<ul>
<li><code inline="">PLAINTEXT://kafka:9092</code>: Allows <strong>Kafka UI inside Docker</strong> to connect.</li>
<li><code inline="">LOCALHOST://localhost:9094</code>: Allows <strong>external apps running on your host</strong> to connect.</li>
<li><code inline="">LISTENER_SECURITY_PROTOCOL_MAP</code>: Defines the security protocol for each listener.</li>
<li><code inline="">LISTENERS</code>: Defines Kafka's network bindings.</li>
</ul>
<p>With this setup:</p>
<ul>
<li>Kafka UI (inside Docker) will connect to <code inline="">kafka:9092</code>.</li>
<li>Your local Kafka client can still connect to <code inline="">localhost:9094</code>.</li>
</ul>
<hr>
<h3><strong>Option 2: Run Kafka UI Outside of Docker Compose</strong></h3>
<p>If you don't want to modify Kafka's listeners, you can run Kafka UI <strong>outside of Docker Compose</strong>.</p>
<ol>
<li>
<p><strong>Stop Kafka UI from Docker Compose</strong>:</p>
<pre><code class="language-bash">docker-compose down kafka-ui
</code></pre>
</li>
<li>
<p><strong>Run Kafka UI on Host Machine</strong></p>
<pre><code class="language-bash">docker run -p 8080:8080 \
  -e KAFKA_CLUSTERS_0_NAME=local \
  -e KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=localhost:9092 \
  --name kafka-ui \
  provectuslabs/kafka-ui:latest
</code></pre>
<ul>
<li>Here, Kafka UI runs <strong>outside of Docker</strong> and directly connects to Kafka at <code inline="">localhost:9092</code>.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Which Option to Choose?</strong></h3>

Scenario | Recommended Option
-- | --
Running both Docker-based Kafka UI & Local Kafka Client | Option 1 (Multiple Listeners in Kafka)
Keeping Kafka UI isolated | Option 2 (Run Kafka UI outside Compose)


<hr>
<p>Would you like me to modify your <strong>Docker Compose</strong> file to implement <strong>Option 1</strong>? 🚀</p></body></html>