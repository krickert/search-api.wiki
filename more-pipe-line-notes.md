Got it! I'll design a comprehensive Micronaut-based data pipeline that integrates Kafka, gRPC, and Google Protocol Buffers while ensuring flexibility for future extensions. The architecture will follow Micronaut's default configurations for load balancing and service discovery while supporting hot-reloading for configuration management.

The pipeline will:
- Use Kafka and gRPC for step-to-step communication, ensuring modularity and pluggability.
- Maintain two Kafka topics per step (main and dead letter queue) with support for reprocessing failed messages.
- Implement a generic forwarder to handle message routing between pipeline steps.
- Support recursion by allowing entire pipelines to be treated as pipeline steps.
- Provide a stream-based request-response logging mechanism for visibility without disrupting the processing flow.

I'll detail the implementation, including:
- Protobuf schema definitions
- Micronaut service implementations for gRPC and Kafka
- Forwarding logic
- Dead letter queue handling
- Pipeline configuration structure

I'll get back to you with a full design plan soon!

# **Scalable Pipeline Architecture with Micronaut, Kafka, and gRPC**

This design outlines a **modular, extensible data pipeline** where each processing step is a Micronaut-based microservice communicating via Kafka or gRPC. It uses **Google Protocol Buffers** for all data serialization to ensure a compact, strongly-typed contract between services. All pipeline stages implement a **common gRPC service interface**, enabling uniform invocation and even recursive pipeline-in-pipeline calls. The system is **configuration-driven** (YAML/properties), supports hot-reloading of configs, and includes robust failure handling with Kafka dead-letter topics for reprocessing. Logging and monitoring are built in via stream-based request/response logging and Micronaut’s tracing support. Below, we detail each aspect of the design:

## **1. Protobuf Data Model and gRPC Interface**

All services share a common Protobuf schema that defines the data objects and the gRPC service. This ensures **platform-neutral, backward-compatible** message formats and a single interface contract for all steps ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)) ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)). The core messages capture the document content, pipeline context, request, and response, along with routing metadata:

```proto
syntax = "proto3";
package pipeline;

// Document or data unit flowing through the pipeline
message PipeDoc {
  string id = 1;              // Unique document ID or key
  bytes content = 2;          // Raw content (e.g., text or binary) for processing
  repeated PipeDoc chunks = 3;// (Optional) Sub-documents if this doc is chunked
  // ... Additional fields (metadata, embeddings, etc.) can be added
}

// Context for a pipeline execution (one "run" of the pipeline)
message SemanticRun {
  string run_id = 1;         // Correlation ID for tracking the pipeline run
  string pipeline_name = 2;  // Name/ID of the pipeline configuration used
  uint32 step_index = 3;     // Index or sequence of current step in the pipeline
  uint32 recursion_depth = 4;// Counter for recursion (if pipeline calls itself)
  repeated ErrorDetail errors = 5;  // Accumulated errors (if any) during the run
}

// Detailed error info for troubleshooting
message ErrorDetail {
  string step_name = 1;      // The pipeline step where the error occurred
  string error_message = 2;  // Human-readable error description
  int32 error_code = 3;      // Application-specific error code (optional)
}

// The request message that each pipeline step receives
message PipeRequest {
  PipeDoc doc = 1;           // The document or data payload to process
  SemanticRun run = 2;       // Pipeline context (tracking IDs, errors, etc.)
}

// The response message each step returns/forwards
message PipeResponse {
  PipeDoc doc = 1;           // The (possibly enriched/modified) document after processing
  SemanticRun run = 2;       // Updated pipeline context (e.g., step_index incremented)
  bool success = 3;          // Whether this step succeeded
  ErrorDetail error = 4;     // Error info if `success` is false (optional)
}

// gRPC service definition – same for all pipeline services
service PipelineService {
  rpc Process(PipeRequest) returns (PipeResponse);
}
```

**Key points of the data model:**

- **`PipeDoc`** holds the content and any sub-units. For example, a “chunking” service can split a document into chunks by populating the `chunks` field with smaller `PipeDoc` entries. Downstream steps can decide to process the main content or the chunks array.
- **`SemanticRun`** carries context through the pipeline. It includes a `run_id` to correlate logs/traces across services, the pipeline name (for pipelines-as-a-service scenarios), and a `step_index` that increments at each step. A `recursion_depth` is used to handle recursive pipeline calls (discussed later). It also contains an `errors` list: rather than failing silently, each service can append an `ErrorDetail` describing any issue while still passing the message along. This provides a built-in audit trail for debugging.
- **`ErrorDetail`** captures the step name and error message (e.g., exception message or validation failure). These can travel with the payload. Notably, by including errors in the message (or in headers), we preserve the original data while adding failure context ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)). This means even if a step fails, the message (with error info attached) can be routed to error handling without losing the content, facilitating reprocessing.
- **`PipeRequest` and `PipeResponse`** wrap the `PipeDoc` and `SemanticRun`. Every pipeline invocation uses these, ensuring a uniform method signature for all services. The `success` flag in `PipeResponse` indicates if the step’s processing was successful. If `false`, the `error` field should contain details. Even on failure, a `PipeResponse` is produced and forwarded (usually into a dead-letter topic) rather than crashing the service, so that errors are handled gracefully.

Using Protocol Buffers for all messages guarantees that all services speak the same language. Protobuf’s efficient binary encoding keeps messages small and fast to transmit ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)) ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)). The .proto definitions serve as the **single source of truth** for our data schema and RPC interface, enabling code generation for clients/servers in any language. We define the gRPC `PipelineService` in the same file as the messages – Protobuf allows bundling service RPC definitions with message types ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=The%20protobuf%20format%20also%20allows,who%20can%20understand%20how%20the)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=The%20protobuf%20format%20also%20allows,who%20can%20understand%20how%20the)), which makes it easy for developers to see in one place what each service does and what data it expects/produces.

**Routing Logic in Protobuf:** Rather than hard-coding routing in the messages, we use the pipeline config (external YAML) to determine how to route messages. However, the `SemanticRun` does carry minimal routing context (`step_index` and `pipeline_name`) so that each step knows where it is in the sequence. We avoid embedding explicit next-step addresses in the message itself to keep the protobuf schema general, but we could include a hint if needed (for example, a string field for `next_step` in `SemanticRun` that the forwarder could use). In this design, routing is mostly handled by the **forwarder logic** and config (see Section 3), not by the message content. This keeps the protobuf definitions business-focused (document + context + error), and routing remains a deploy-time concern.

## **2. Micronaut Services: Kafka Consumers and gRPC Handlers**

Each pipeline stage is implemented as a **Micronaut service** that can consume messages from Kafka and/or handle gRPC calls. We leverage Micronaut’s support for Kafka and gRPC in a idiomatic way, avoiding vendor-specific code so the services remain portable across environments (AWS MSK, Confluent, etc.). All services implement the same gRPC contract (`PipelineService.Process`) defined above. 

**gRPC Endpoint Implementation:** In Micronaut, gRPC services are typically implemented by extending the generated base class (from the proto) and registering as a bean. For example, when we compile the proto, we get a Java class `PipelineServiceGrpc.PipelineServiceImplBase`. Our service (say, `ChunkService`) will extend this and override `process(...)`. We annotate it with `@Singleton` (or `@Prototype`) so Micronaut detects it. Micronaut’s gRPC server will automatically bind any bean that is a `BindableService` (i.e. a gRPC service implementation) at runtime ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)) – no manual server setup needed. For instance:

```java
import jakarta.inject.Singleton;
import io.grpc.stub.StreamObserver;

@Singleton  // Registers this service as a gRPC server bean
public class ChunkService extends PipelineServiceGrpc.PipelineServiceImplBase {

    @Override
    public void process(PipeRequest request, StreamObserver<PipeResponse> responseObserver) {
        // Business logic: e.g., chunk the input text into smaller parts
        PipeDoc inputDoc = request.getDoc();
        PipeDoc chunkedDoc = performChunking(inputDoc);  // your chunking logic
        // Prepare response
        PipeResponse.Builder respBuilder = PipeResponse.newBuilder()
                                            .setDoc(chunkedDoc)
                                            .setRun(request.getRun())
                                            .setSuccess(true);
        // (If an error occurred during chunking, set success=false and respBuilder.setError(...))
        PipeResponse response = respBuilder.build();
        responseObserver.onNext(response);
        responseObserver.onCompleted();

        // Forward to next step (if using gRPC chaining, or this can be omitted for Kafka – see Forwarder)
        forwarder.forward(response, "chunk"); 
    }

    private PipeDoc performChunking(PipeDoc doc) {
        // ... implement chunk splitting, populate PipeDoc.chunks ...
        return doc.toBuilder()  // for simplicity, return the same doc or a modified one
                 .addAllChunks(generateChunksFrom(doc.getContent()))
                 .build();
    }

}
```

In this snippet, `forwarder.forward(response, "chunk")` indicates handing off the result to the next step. The forwarder (explained in Section 3) knows what “next step” corresponds to the current step (“chunk”) and will route the message accordingly (either via Kafka or gRPC). Notably, if the pipeline is configured such that the **next hop is via Kafka**, the gRPC service might simply log or store the result and let a Kafka producer (perhaps triggered elsewhere) send it on. In a pure gRPC chain, the service could directly call the next service’s gRPC stub.

**Kafka Consumer Implementation:** Each service also can listen on a Kafka topic for its input. We use Micronaut’s `@KafkaListener` and `@Topic` annotations to define consumers. For example, if the chunking service is fed by a Kafka topic `"docs.to.chunk"`, we can have:

```java
import io.micronaut.configuration.kafka.annotation.KafkaListener;
import io.micronaut.configuration.kafka.annotation.Topic;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@KafkaListener(groupId = "pipeline-chunk-listeners", offsetReset = OffsetReset.EARLIEST)
public class ChunkKafkaListener {
    private static final Logger LOG = LoggerFactory.getLogger(ChunkKafkaListener.class);

    @Topic("docs.to.chunk")
    public void receive(PipeRequest request) {
        LOG.debug("Received document {} for chunking via Kafka", request.getDoc().getId());
        // Process the message just like the gRPC handler would
        PipeResponse response = chunkService.process(request);
        // Forward result to next step (via Forwarder)
        forwarder.forward(response, "chunk");
    }
}
```

Micronaut will automatically deserialize the incoming Kafka message to our `PipeRequest` type, provided we’ve configured the Kafka binder to use Protobuf. (In practice, we might need to specify a custom **serde**: e.g., using Kafka’s ByteArray deserializer and then parsing into `PipeRequest`. We can integrate Confluent Schema Registry’s Protobuf serde or manually handle serialization by sending `PipeRequest.toByteArray()` as the Kafka payload. The key point is that the **Kafka message contains the Protobuf binary** for `PipeRequest`, so no JSON or other translation is needed.)

The example above uses Micronaut’s declarative consumer API: `@KafkaListener` on the class to enable Kafka consumption and `@Topic("...")` on the method to subscribe to a specific topic ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)). The `OffsetReset.EARLIEST` ensures we start from beginning for new consumers (useful in dev/test). The method signature directly uses `PipeRequest` as the message type; Micronaut will use the configured deserializer to convert the Kafka record’s value to `PipeRequest`. This keeps our code clean – no manual Kafka poll loop needed. Similarly, for producing messages, Micronaut allows creating a `@KafkaClient` bean.

**Kafka Producer Implementation:** To forward messages to the next Kafka topic, we use Micronaut’s `@KafkaClient`. For example:

```java
import io.micronaut.configuration.kafka.annotation.KafkaClient;
import io.micronaut.configuration.kafka.annotation.Topic;

@KafkaClient
public interface PipelineProducer {
    @Topic("<<DYNAMIC>>")
    void sendToTopic(String topicName, PipeResponse message);
}
```

Micronaut will generate an implementation of this interface at compile time ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=At%20compile%20time%20Micronaut%20will,Inject)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=At%20compile%20time%20Micronaut%20will,Inject)). We can inject `PipelineProducer` into our forwarder or services. The method uses a dynamic topic: by not hardcoding the topic in the annotation and instead accepting it as a parameter (`@Topic("<<DYNAMIC>>")` is pseudocode here — in Micronaut, you can also use `@Topic` on the parameter itself or overload methods ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaClient%20%20annotation,making%20it%20a%20method%20argument)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaClient%20%20annotation,making%20it%20a%20method%20argument))). This allows the forwarder to call `producer.sendToTopic(nextTopic, responseMessage)` based on config.

All Micronaut Kafka communication relies on the **standard Apache Kafka client** under the hood. This means connecting to Amazon MSK or Confluent Kafka is just a matter of configuration (bootstrap servers, security protocol, etc.), **with no code changes or vendor-specific APIs**. For instance, if using Confluent Cloud, we’d set SASL/SSL properties in `application.yml`, but still use the same `PipelineProducer` and `@KafkaListener` in code. This design choice ensures **portability** – we avoid any proprietary frameworks, and use Micronaut’s abstractions which are thin wrappers over the Kafka Java client (making it easy to tune or extend).

**Uniform gRPC Interface:** Because every service implements `PipelineService.Process`, one service can call another easily via gRPC. Micronaut can inject gRPC clients too using `@GrpcChannel` and the generated stub. For example, if the “chunk” service needs to call the “embed” service via gRPC (instead of Kafka), it can use a stub generated from the same proto. This uniform interface means **our pipeline steps are interchangeable** – whether a step is invoked via Kafka message or direct gRPC call, the input/output schema is the same, and the behavior is consistent.

In summary, **each pipeline microservice** has:
- A gRPC server endpoint (`PipelineService.Process`) for synchronous or direct calls.
- A Kafka listener on its intake topic for async message consumption.
- A Kafka producer (client) to emit results to the next step’s topic (if the next step uses Kafka).
- (Optionally) a gRPC client stub to call the next service directly if configured so.

All of these are configured using Micronaut’s native features (annotations and DI), keeping the implementation concise and idiomatic to Micronaut. This also means features like Micronaut’s service discovery, distributed tracing, and cloud config support automatically apply to our services ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=Micronaut%20adds%20the%20following%20features,to%20the%20gRPC%20experience)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=Micronaut%20adds%20the%20following%20features,to%20the%20gRPC%20experience)).

## **3. Generic Message Forwarder and Pipeline Orchestration**

To decouple the pipeline configuration from code, we implement a **generic Forwarder** component that each service uses to route messages to the next step. The Forwarder reads a **pipeline configuration** (loaded from YAML/properties) that describes the sequence of steps and the communication method between them. This allows dynamic routing: the same code can decide at runtime whether to send the message to a Kafka topic or via gRPC, based on config for that pipeline step.

**Pipeline Configuration Structure:** We define in a config file (e.g. `application.yml` or a dedicated `pipeline.yml`) the ordered steps and their routing info. For example:

```yaml
pipeline:
  name: "semantic-index-pipeline"
  steps:
    - id: "chunk"                 # step name
      next: "embed"               # next step id
      transport: "kafka"          # use Kafka to forward
      topic: "docs.to.chunk"      # the topic this step listens on (for forwarder verification)
      next_topic: "docs.to.embed" # the Kafka topic to send results to
    - id: "embed"
      next: "nlp"
      transport: "grpc"           # call next via gRPC
      target: "nlp-service:50051" # address for gRPC (could also use service discovery name)
    - id: "nlp"
      next: "index"
      transport: "kafka"
      next_topic: "docs.to.index"
    - id: "index"
      transport: "none"           # final step, stores in search index
      indexName: "documents_idx"
```

*(The above is a conceptual example; the exact YAML structure can vary. You might nest these under pipeline name, etc.)*

This config tells us: **Chunk** -> **Embed** -> **NLP** -> **Index**. Chunk forwards via Kafka (to `docs.to.embed` topic), Embed forwards via gRPC to `nlp-service`, NLP forwards via Kafka to `docs.to.index`, and Index is the terminal step (no forward, it writes to the search engine).

The Forwarder component uses such config to drive routing. It can be implemented as a singleton bean that each service injects, or even as an abstract base class that pipeline services extend. The forwarder exposes a method like `forward(PipeResponse response, String currentStepId)` which looks up the `currentStepId` in the config to find where to send the **response** next.

**Forwarder Logic (Pseudo-code):**

```java
@Singleton
public class Forwarder {
    @Inject PipelineProducer kafkaProducer;       // Micronaut Kafka client for producing
    @Inject @Client("nlp-service") PipelineServiceGrpc.PipelineServiceBlockingStub nlpClient;
    // ... similarly, we might inject stubs for other services or use dynamic channel resolution
    
    @Inject PipelineConfig pipelineConfig; // Bean holding the parsed YAML config

    public void forward(PipeResponse response, String currentStep) {
        PipelineStepConfig stepCfg = pipelineConfig.getStep(currentStep);
        if (stepCfg == null || stepCfg.getTransport().equals("none")) {
            // No forwarding (end of pipeline)
            handleTerminalStep(response);
            return;
        }
        String nextId = stepCfg.getNext();
        PipelineStepConfig nextCfg = pipelineConfig.getStep(nextId);
        if (nextCfg == null) {
            // No next step defined (safety check)
            return;
        }
        // Update the run context for next step
        PipeResponse updatedResp = incrementStepIndex(response, nextId);
        switch (nextCfg.getTransport()) {
            case "kafka":
                String topic = nextCfg.getTopicName(); // next step's intake topic
                kafkaProducer.sendToTopic(topic, updatedResp);
                break;
            case "grpc":
                // Determine which gRPC client to call based on nextId or target address
                PipelineServiceGrpc.PipelineServiceBlockingStub stub = grpcClientFor(nextId);
                PipeResponse nextResponse = stub.process(updatedResp.getDoc(), updatedResp.getRun());
                // Optionally, handle the nextResponse synchronously or even do recursive forward if needed
                break;
        }
    }
}
```

In this pseudo-code, `PipelineConfig` is a custom bean bound to the YAML structure (could use Micronaut’s `@EachProperty` or `@ConfigurationProperties`). The forwarder obtains the config for the current step, finds the next step, and then uses the specified transport to forward. If the transport is Kafka, it uses the injected `PipelineProducer` to send the message to the next step’s topic. If gRPC, it finds or creates a gRPC client stub for the next service. Micronaut makes it easy to inject gRPC clients via `@Client("<serviceName>")` if using service discovery, or one can manually create channels. In the example, we injected `nlpClient` stub for the NLP service (identified by `"nlp-service"`). In a more generic solution, the forwarder might maintain a map of stubs keyed by step ID, or use Micronaut’s Service Discovery to resolve hostnames ([Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=) supports service discovery for clients ([Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=))).

**Reactive vs Blocking Forwarding:** The design can support both. The example shows a blocking stub for gRPC and a fire-and-forget Kafka send. We could also use reactive streams (Micronaut supports Project Reactor or RxJava) where each `PipeRequest` flows through a Flux. For instance, a Kafka listener could emit a `PipeRequest` into a Flux stream; the forwarder could then call the next service’s gRPC asynchronously and map to the next `PipeResponse`, etc., chaining steps in a non-blocking flow. The mention of `onNext()` in the prompt suggests thinking in terms of a stream observer or reactive subscriber – which aligns with the idea of treating each pipeline message as a stream event that the forwarder consumes and pushes forward. 

However, to keep things simpler and decoupled, our design treats Kafka as the buffering mechanism between steps. So we typically do **one step at a time**: consume message -> process -> produce to next. This naturally throttles and decouples each stage (each stage can scale independently, reading from its Kafka topic when ready). If a stage is configured to use gRPC for the next hop, that becomes a synchronous call – in those cases, we may deploy the two services (caller and callee) closely or ensure the gRPC call is fast to not block too long. Alternatively, the forwarder could use an **async stub** or return a future. Micronaut’s Kafka client can also return a `Publisher` or `CompletableFuture` instead of void for non-blocking sends ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=Note%20that%20since%20the%20,blocking%20message%20delivery)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=Note%20that%20since%20the%20,blocking%20message%20delivery)).

**Pipeline as a Service:** It’s worth noting the **pipeline as a whole** can be treated as a gRPC service with the same interface. We could have a top-level Orchestrator service that exposes `PipelineService.Process` and simply acts as an entry point: it receives a `PipeRequest` and then internally uses the forwarder to dispatch to the first step (maybe via Kafka to decouple the caller). This orchestrator could wait for the final response or just acknowledge receipt. In many cases, we might not need a separate orchestrator service – the first step’s Kafka topic (or gRPC endpoint) can serve as the pipeline entry. But having a pipeline-level service is useful for recursion and external API integration (the user of the pipeline just calls this one service and the pipeline kicks off).

Thus, the forwarder plus config gives us **modularity and flexibility**: adding a new step or changing a communication pattern is as simple as editing the YAML config. We can even switch a step from local gRPC to remote Kafka by config, without code changes, enabling testing different performance trade-offs or deploying in different environments (e.g., use direct gRPC in a small deployment, but switch to Kafka topics when decoupling for scale).

## **4. Configuration Management and Hot-Reloading**

The pipeline configuration (steps, topics, endpoints, etc.) is externalized in property/YAML files. Micronaut’s **cloud-native configuration** support ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)) allows us to source this config from files, environment, or a config server (Consul, etc.). The goal is to **hot-reload** the pipeline definition without restarting services. 

**Configuration Structure:** As shown, we likely have a section in `application.yml` (or a separate config) that lists pipeline steps. We can bind this to a bean, for example:

```java
@Singleton
@ConfigurationProperties("pipeline")
public class PipelineConfig {
    String name;
    List<PipelineStepConfig> steps;
    // getters and setters
    // We can add a Map<id, PipelineStepConfig> for quick lookup as well
}

public class PipelineStepConfig {
    String id;
    String next;
    String transport;  // "kafka", "grpc", or "none"
    String topic;      // for Kafka transport, the topic to listen on (current step's input)
    String nextTopic;  // for Kafka, the topic to send output to (if transport==kafka)
    String target;     // for gRPC, the target service address or identifier
    // ... other fields like any specific configs for step (e.g., index name)
}
```

Micronaut will populate this bean at startup from the YAML. To support **hot-reloading**, we take advantage of Micronaut’s refresh scope. Micronaut allows emitting a `RefreshEvent` to trigger reloading of configuration beans marked as refreshable. We can annotate `PipelineConfig` with `@io.micronaut.runtime.context.scope.Refreshable` to indicate it should be rebuilt on config changes. If using an external config source (like Consul or Spring Cloud Config), one can configure it to push changes or have the app poll for changes. On detecting a change (or via an admin trigger), a `RefreshEvent` can be published in the application context, causing Micronaut to rebind the latest config values ([[java - Micronaut @Refreshable not working as expected - Stack Overflow](https://stackoverflow.com/questions/65124444/micronaut-refreshable-not-working-as-expected#:~:text=%40Inject%20private%20ConfigBean%20config%3B)](https://stackoverflow.com/questions/65124444/micronaut-refreshable-not-working-as-expected#:~:text=%40Inject%20private%20ConfigBean%20config%3B)) ([[java - Micronaut @Refreshable not working as expected - Stack Overflow](https://stackoverflow.com/questions/65124444/micronaut-refreshable-not-working-as-expected#:~:text=%40Produces%28MediaType.TEXT_PLAIN%29%20public%20String%20refresh%28%29%20,)](https://stackoverflow.com/questions/65124444/micronaut-refreshable-not-working-as-expected#:~:text=%40Produces%28MediaType.TEXT_PLAIN%29%20public%20String%20refresh%28%29%20,)). 

In practice, we might implement a simple file-watching thread or use Micronaut’s Cloud Config which can watch for changes. For example, if using Consul KV store, updating the pipeline config there and hitting a refresh endpoint could update the bean without restart.

When `PipelineConfig` is reloaded, the Forwarder (or whichever component holds the pipeline logic) should be made aware. If the forwarder looks up the config from the bean on each call, then it will naturally use the new values next time a message comes through. If it cached any routing decisions, we ensure it updates those caches.

**Hot-reload Example:** Suppose we add a new step between “embed” and “nlp” for a new enrichment. We update the YAML to insert that step. Once the config is updated and refresh event fired, the forwarder’s `PipelineConfig` bean now has the new step in the list. The next message that comes through “embed” will see that `embed`’s `next` is now the new step (instead of `nlp`). The embed service’s forwarder will then route to the new step (maybe by sending to its Kafka topic). If that new step service is already deployed and listening on the topic, it will start receiving data. In this way, we get **dynamic reconfiguration** without downtime.

Micronaut’s emphasis on *cloud-native config* ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)) means we can also externalize environment-specific settings (like Kafka broker URLs, credentials, gRPC target addresses, etc.) in different config files or profiles, and even refresh them at runtime if needed. Our pipeline architecture benefits from this by enabling on-the-fly tuning and re-wiring.

To summarize, **configuration management** is handled via Micronaut’s configuration properties for defining the pipeline. We enable **hot-reloading** by using refreshable config beans and external config sources or manual triggers (no code redeploy required to change the pipeline flow). This makes the system highly adaptable: e.g., we can respond to new requirements by updating a config and all running pipeline instances will adjust, or even toggle a step off (by changing a transport to “none” or rerouting its input to skip it) in case of failures.

## **5. Error Handling and Dead Letter Queues**

Reliability is critical in a data pipeline. Each pipeline step is equipped with a **primary topic** for normal processing and a **Dead Letter Queue (DLQ)** topic for failures. The DLQ is a Kafka topic where messages that could not be processed (due to errors/exceptions in the service) are sent for later analysis or reprocessing. This follows the Dead Letter Channel integration pattern ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20Dead%20Letter%20Queue%20,messages%20that%20are%20not%20processed)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20Dead%20Letter%20Queue%20,messages%20that%20are%20not%20processed)), applied in Kafka as separate topics per step ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)).

**Per-Step DLQ Topics:** For a step with ID “embed”, for example, we have a topic like `docs.to.embed` for normal input, and `docs.to.embed.dlq` (or similar naming convention) as the DLQ. The Micronaut Kafka listener for the embed service listens on `docs.to.embed`. If processing a message throws an exception or cannot produce a valid result, the service will catch that error. Instead of losing the message, it will publish the message (or a transformed error message) to `docs.to.embed.dlq`. The `PipeResponse` message sent to DLQ will have `success=false` and the `error` field populated with the exception info. We also include the original `PipeDoc` (and any partial changes) in the DLQ message so that nothing is lost.

This approach ensures **failed messages are not dropped** but routed to a holding area. Operators or automated jobs can then inspect and replay those messages. For example, an ops team member might fix a data issue and re-publish the DLQ message back to the main topic to retry processing.

**Implementing DLQ in Micronaut:** We can integrate DLQ publishing into the forwarder or into an AOP advice around the processing logic. For instance, we could wrap the call to `chunkService.process(request)` in a try-catch. If an exception occurs, we create a `PipeResponse` with the error and call `kafkaProducer.sendToTopic("docs.to.chunk.dlq", response)`. Alternatively, the service itself can catch exceptions and use a specific Kafka client for DLQ. For clarity, we might have another `@KafkaClient` defined for DLQ topics, or reuse `PipelineProducer` by just specifying the DLQ topic name.

The error detail in the message helps debugging. Additionally, as a best practice, we may include the **failure cause in the Kafka message headers** too ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)). For example, set a header `error.class = "NullPointerException"` and `error.msg = "... stacktrace ..."`. This way, consumers (or tooling like Kafka UI or connectors) can quickly see error metadata without parsing the protobuf. But the same info is also inside our Protobuf `ErrorDetail` for completeness.

**Reprocessing Strategy:** Because the DLQ messages carry the original payload, we can re-ingest them when ready. This could be manual (someone moves messages from DLQ topic back to main topic) or automated via a **retry service**. An automated approach might be: a separate Micronaut service listens on each DLQ topic, and for each message, decides whether to retry immediately or later (perhaps implementing an exponential backoff or sending to a “retry later” topic). For simplicity, our design leaves reprocessing as an external concern – the important part is that DLQ messages are **processable** (the format is the same `PipeResponse` with error info). The presence of error info does not prevent reprocessing; the consumer of DLQ could choose to clear the `errors` list and send the `PipeDoc` through again.

Another advantage of including error details is the pipeline can be made **error-tolerant** if desired. For example, we could configure a step to continue even if it had an error, simply forwarding the error along in the `SemanticRun.errors` list and moving to next step. The next step might still try to do its work, or it might check and decide to skip because a prior error was fatal. This behavior can be configured per pipeline or per error type. In cases where a step’s failure means the whole pipeline should stop, the forwarder would instead route the message to DLQ of that step and not call downstream steps. In other cases, we might allow downstream steps to proceed (for instance, a non-critical enrichment fails, but we still want to index the original doc sans that enrichment – with an error note attached). The **design supports both modes** because each message carries its error history. We ensure final storage (search index) can capture those errors too if needed (e.g., index a flag “had_error=true” so that document can be flagged for review).

To summarize failure handling:
- Every Kafka consumer in the pipeline has a corresponding DLQ topic. A message that can’t be processed in the normal path is sent to DLQ rather than dropped.
- The **original key and value are preserved** as much as possible in the DLQ message, modifying only what’s needed to note the error ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)). This makes it straightforward to reprocess: the message looks just like a normal output (PipeResponse) with an error flag.
- Micronaut’s Kafka client and config make it easy to produce to DLQ topics. We might set these topics with longer retention (so we don’t lose the messages before we can fix them).
- Optionally, implement a **retry mechanism** reading from DLQs and pushing back to main topics when appropriate (with human oversight or automated rules).

This robust DLQ setup increases the pipeline’s resilience. Combined with monitoring on DLQ topic sizes and contents, we gain visibility into failure rates and can continuously improve the pipeline.

## **6. Enabling Recursion and Pipeline-as-a-Step**

One powerful feature of this design is the ability to treat the **entire pipeline as a step within itself or another pipeline**, enabling recursive processing or multi-pass algorithms. Because every interaction is via the same interface (PipeRequest -> PipeResponse), a pipeline can call another pipeline just like it would call an atomic service.

**Pipeline calling itself:** Suppose we have a use case where after completing all steps, we realize the output could benefit from another round of processing (maybe the document was updated with new info that triggers another chunk->embed->NLP cycle). We can achieve this by configuring the last step’s “next” to point back to the first step (or to a specific step earlier in the pipeline). Essentially, the pipeline’s output is fed as input to itself. The `Forwarder` would recognize that “next” is the pipeline’s own entry topic or service and would send the message accordingly. 

For example, in our config if we set `nlp.next = chunk` (instead of “index”), the pipeline would loop back: chunk -> embed -> nlp -> (back to chunk) ... etc. This of course can lead to an infinite loop if unchecked, so we utilize the `recursion_depth` in `SemanticRun`. Each time a pipeline step sees that the next is actually a “previous” step, we increment `recursion_depth`. We can enforce a max depth (configured globally or per pipeline) – e.g., no message can loop more than 3 times. If the depth is exceeded, we break the loop, perhaps by sending to a **final DLQ** or by forcing the last iteration to skip the recursive call.

A safer approach to recursion is to treat the *whole pipeline* as a unit that can be invoked by another. For instance, we might have Pipeline A’s last step configured to call Pipeline B (via gRPC or Kafka). Pipeline B could even be the same as A (hence recursion). In implementation, this could mean Pipeline A’s forwarder produces to Pipeline B’s input topic (or calls its gRPC). Since Pipeline B is also a `PipelineService`, this is seamless. We just need to ensure to carry over the context (`run_id` could be the same or we generate a new one for B but link them via a parent ID).

**Use cases for recursion:** 
- **Iterative enrichment**: Run the pipeline repeatedly until data is fully normalized or no new entities are found in text, etc.
- **Batching and splitting**: A pipeline might aggregate results and then you want to feed the aggregate back in as a new document for further processing.
- **Pipeline composition**: Treat a complex pipeline as a single step in a larger meta-pipeline. E.g., Pipeline X does heavy NLP, Pipeline Y does image processing; you can have a master pipeline that invokes X then Y then stores results. They all share the same message types, so plugging one pipeline into another is natural.

**Implementation considerations:** The recursion or self-call can be achieved simply by configuration (point next to the pipeline’s own entry). The forwarder doesn’t actually need special code for recursion versus any other next step – it will follow the config. The only addition is tracking `recursion_depth` to avoid infinite loops. We can implement a check like: if `nextId == "chunk"` (the first step) and that equals some known starting step, then increment depth. If depth > N, log a warning and stop forwarding further (maybe send to a “pipeline.dlq” topic for unresolvable loops).

Another strategy is to deploy the *pipeline orchestrator* as a gRPC service that internally calls the first step and waits for final output (synchronous pipeline execution). This orchestrator can call itself or another orchestrator recursively. However, that introduces tight coupling. The design we prefer is more **event-driven recursion**: the message just loops through Kafka topics if needed, which is naturally load-balanced and fault-tolerant (and doesn’t tie up threads waiting). This fits the overall async model.

In summary, by leveraging the consistent interface and message format, we **enable recursion**:
- We can configure a pipeline step to target the pipeline’s own input, effectively creating a loop.
- Use the `SemanticRun.pipeline_name` and `recursion_depth` to detect and control recursive invocations.
- Ensure termination either by data conditions or a max depth to prevent endless cycling.
- This capability shows the flexibility of the design – the pipeline can not only have steps, but those steps themselves can be entire pipelines (composing multiple smaller pipelines into bigger ones).

## **7. Logging and Monitoring**

Observability is built into the pipeline so we can trace each document’s journey and diagnose issues in real time. We implement **stream-based logging** of request and response events at each step, meaning every time a `PipeRequest` is received or a `PipeResponse` is sent, we log an entry (with the run_id, step, and any error info). This essentially creates an audit trail for the pipeline’s activity.

**Logging Implementation:** In Micronaut, we can use AOP interceptors or simply add logging in our Kafka listener and gRPC methods. For example, in the `ChunkKafkaListener.receive()` method above, we log the received document ID. Similarly, after processing and before forwarding, we could log “Chunking completed for doc X, forwarding to Embed”. If using gRPC, we might implement a **ServerInterceptor** that intercepts the `Process` calls and logs the request and response objects (possibly in a non-blocking way). [Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types) supports interceptors as beans ([Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)), so we could write a `LoggingInterceptor` that on each call logs the metadata. 

We also propagate a **correlation ID** (`run_id`) via the `SemanticRun`. We can include this in log statements (Micronaut’s logging MDC could be used by putting `run_id` into MDC context during that request’s processing). This allows grouping logs by pipeline execution when viewing in a log aggregator.

**Stream-Based Logging:** The wording suggests we treat the sequence of events for a single message as a stream and log each transformation. We could implement this by having the **forwarder** also act as a logger: every time `forward()` is called, it logs “Step X produced output Y (success/fail) -> sending to Z”. Because the forwarder sees every transition, it’s a good central point to log the flow. Another approach is to emit these logs as **events to a monitoring topic**. For example, each service on processing a message could produce a small log event to a Kafka topic like `pipeline.logs` with details (run_id, step, timestamp, outcome). This would be a non-intrusive way to collect processing events without writing to disk logs. A separate monitoring service or consumer can read `pipeline.logs` and, for instance, feed a dashboard.

Micronaut also makes it straightforward to integrate **distributed tracing** (using Zipkin, Jaeger, etc.) ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)). Since gRPC is used, we can propagate trace IDs over gRPC and Kafka (for Kafka, include trace info in headers). Micronaut’s OpenTracing or Micrometer integration can capture spans for each Kafka listener and each gRPC call. This means in a trace viewer, you would see a span for “chunk service process”, then a span for “embed service process”, etc., all under one trace ID (the run_id can be tied to the trace). This gives deep visibility without manual logging of each step’s latency.

**Monitoring metrics:** Each service can emit metrics (e.g., how many docs processed, how many errors). Micronaut has Micrometer support to easily count events. For instance, increment a counter for `pipeline.chunk.requests` and `pipeline.chunk.errors`. These metrics, along with Kafka consumer lag metrics (how many messages pending in each topic), help monitor throughput and backpressure in the pipeline.

Crucially, all logging/monitoring is done **asynchronously and non-blocking** relative to the main processing. Writing to log files or even Kafka logging topics should not slow down the pipeline significantly. We use either separate threads or let the logging be handled by Micronaut’s async logging capabilities. This satisfies “visibility into pipeline execution *without interfering* with primary processing.”

**Example Logging Output:** (for one document with run_id `123`):
```
RUN123 [ChunkService] Received doc 45 (size=10KB)
RUN123 [ChunkService] Produced 5 chunks, forwarding to EmbedService
RUN123 [EmbedService] Received doc 45 (5 chunks)
RUN123 [EmbedService] Generated embeddings (vector size=768) for doc 45, forwarding to NLPService
RUN123 [NLPService] Received doc 45, extracting entities
RUN123 [NLPService] ERROR at NLPService: NullPointerException ... (logged error details), forwarding to NLP DLQ
RUN123 [IndexService] Received doc 45 - SKIPPED indexing due to prior error
```
In the above imaginary log, we see each step’s events. The NLPService encountered an error, forwarded to DLQ. The IndexService in this scenario might either not receive the message at all (if NLP didn’t forward on success path), or if it did, it might check `success` flag and skip. In any case, we have clear logs of each stage. These logs (or traces) make debugging easy: one can follow the run_id through all steps.

Additionally, the pipeline could provide an **admin interface** (HTTP or gRPC) to query the status of a `run_id` – possibly by looking up logs or if we store the final PipeResponse in a temporary store. But that’s an extra; often, logs and external monitoring suffice.

## **8. Summary and Flexibility**

This Micronaut-based pipeline architecture offers a **scalable, flexible processing engine**:
- **Modularity:** Each step is isolated, communicating via well-defined messages over Kafka/gRPC. This makes it easy to add, remove, or reorder steps via configuration, without changing code in other steps.
- **Unified Interface:** A single gRPC service definition for all steps means that whether a step is performing text chunking, embedding generation, or NLP enrichment, it looks the same from the outside. This contract-first design ensures all teams (and languages) adhere to the same data structures ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)) ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=backwards%20compatible%2C%20and%20protobufs%20are,to%20send%20over%20the%20wire)).
- **Asynchronous Pipeline with Synchronous Options:** Kafka decouples the steps (providing buffering and scalability), while gRPC allows efficient direct calls when needed. The ability to choose per hop allows optimizing performance versus reliability trade-offs. And since both gRPC and Kafka use Protobuf binary payloads, our data model is consistent across both mediums (no translation needed).
- **Robust Error Handling:** Dead letter queues for each stage improve reliability. The inclusion of error info in responses means errors are *first-class citizens* in the system, not hidden. Operators can inspect exactly where and why a failure happened by looking at the `PipeResponse` in DLQ, and then replay it after fixes. This design aligns with best practices for streaming error handling in Kafka (using DLQ topics) ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)).
- **Configuration-Driven:** The use of external YAML/properties for pipeline definition and Micronaut’s refresh capabilities ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=)) means the pipeline can evolve at runtime. It avoids hardcoding topic names or endpoints in code, reducing the chance of mistakes and easing deployments to different environments (e.g., dev vs prod might use different Kafka clusters or enable/disable certain steps).
- **Recursion and Composition:** The pipeline can call itself or other pipelines, enabling complex workflows and reusability. This is possible without special-case code simply because all pipelines and steps speak the same protocoled language.
- **Micronaut-Native Implementation:** We stick to Micronaut’s conventions and features: annotation-based Kafka listeners ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)) and clients, gRPC services as beans ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)), cloud config, etc. No vendor lock-in or proprietary libraries are used – for example, if in the future we switch to a different messaging system (say RabbitMQ), we could adapt the forwarder but keep the rest of the pipeline the same. Micronaut’s abstraction over Kafka and its support for gRPC make it an excellent fit for this polyglot communication scenario.

By leveraging these design elements, the resulting pipeline is **scalable (horizontally, by adding more instances per service or more Kafka partitions), resilient (with DLQ and retry), and easy to observe**. Each piece can be developed and deployed independently, and the overall flow can be managed by ops through config changes and monitoring, rather than code deployments. This meets the requirements and provides a solid foundation for future extensions (like adding new kinds of processing steps, integrating a schema registry for Protobuf compatibility checks, or even swapping out the final storage target).

**References:**

- Ben Ibinson, *“Building scalable microservices with gRPC”*, Bugsnag Blog – on choosing gRPC+Protobuf for a polyglot microservice pipeline ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=While%20work%20on%20the%20Releases,js)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=While%20work%20on%20the%20Releases,js)) ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=Protocol%20Buffers%2C%20or%20protobufs%2C%20are,efficient%20binary%20format%2C%20also%20developed)). This highlights Protobuf’s efficiency and compatibility benefits and how service definitions and messages are in one proto file ([[gRPC Microservices: Building Scalable Microservices | Insight Hub Blog](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=The%20protobuf%20format%20also%20allows,who%20can%20understand%20how%20the)](https://www.bugsnag.com/blog/grpc-and-microservices-architecture/#:~:text=The%20protobuf%20format%20also%20allows,who%20can%20understand%20how%20the)).
- Micronaut Documentation – *[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaClient%20%20annotation,making%20it%20a%20method%20argument)* and *Micronaut gRPC*:
  - Using `@KafkaClient` and `@KafkaListener` for declarative Kafka producers/consumers ([[Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaClient%20%20annotation,making%20it%20a%20method%20argument)) ([Micronaut Kafka](https://micronaut-projects.github.io/micronaut-kafka/latest/guide/#:~:text=1%20The%20%40KafkaListener%20%20is,that%20will%20receive%20the%20value)).
  - [Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types) server auto-registers any `BindableService` bean, simplifying service setup ([Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=By%20default%2C%20the%20server%20will,beans%20of%20the%20following%20types)).
  - Micronaut features like Distributed Tracing and Cloud Native config facilitate monitoring and config changes ([[Micronaut gRPC](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=Micronaut%20adds%20the%20following%20features,to%20the%20gRPC%20experience)](https://micronaut-projects.github.io/micronaut-grpc/4.8.0/guide/#:~:text=Micronaut%20adds%20the%20following%20features,to%20the%20gRPC%20experience)).
- Kai Waehner, *“Error Handling via Dead Letter Queue in Apache Kafka”* – explains the DLQ pattern in Kafka (using separate topics for failed messages) ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)) and recommends including failure cause with the message for analysis ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20failure%20cause%20should%20be,of%20historical%20events%20are%20straightforward)), practices we adopted in our design.






# part 2

Thanks for the details! I'll design the full gRPC interface definitions, PostgreSQL schemas for the ledger tracking, and how DocumentDB can be used for document metadata. The system will:

- **Track crawl states**: Full crawls, delta crawls, and live updates.
- **Manage failures**: Configurable retry logic, dead letter queue for failed documents.
- **Integrate with Kafka Connect**: Design an S3-to-Kafka source connector for event-driven crawling.
- **Monitor system health**: Detect hanging processes, timeouts, and flaky source systems.
- **Optimize scalability**: Ensure the ledger can handle large-scale data ingestion while keeping it simple initially.

I'll deliver a full design including gRPC service definitions, database schemas, and how it fits into your existing pipeline. Stay tuned!

# Scalable Ledger-Based Crawl Tracking System Design

## Database Structure

### PostgreSQL Crawl Ledger  
Use **PostgreSQL** as a central ledger to track the crawl state of each document. This relational store will maintain a **record per document** with fields such as: document ID, last crawl timestamp, crawl status (e.g. pending, success, failed), retry count, and any error message. For an alpha release, a single table (e.g. `crawl_ledger`) is sufficient to start, with an index on document ID. Each entry in this ledger acts as the source of truth for crawl progress. The ledger enables reliable tracking since it's durable and can be queried to resume or audit crawls. (In future expansions, consider adding a separate history table for each crawl attempt to preserve an immutable log of changes.)  

**PostgreSQL Schema Example**:  
```sql
CREATE TABLE crawl_ledger (
    doc_id          TEXT PRIMARY KEY,
    last_crawl_time TIMESTAMP,
    status          VARCHAR(20),   -- e.g. 'PENDING', 'SUCCESS', 'FAILED', 'RETRYING'
    retry_count     INT DEFAULT 0,
    last_error      TEXT,
    next_retry_time TIMESTAMP
);
```  
This design starts simple (one database and table) and can evolve by partitioning or sharding if the number of documents grows large (e.g. billions of records). For now, it provides a straightforward way to **upsert** crawl status and ensure each document is accounted for in the crawl process.  

### DocumentDB for Document Metadata  
Use **Amazon DocumentDB** (a MongoDB-compatible JSON document store) to hold **document metadata and extracted info**. Each document gets a JSON entry in a collection (e.g. `documents`) keyed by its ID. DocumentDB is a good fit because it offers schema flexibility – new metadata fields can be added without migrations – and it scales to large datasets with high availability ([[Stream data with Amazon DocumentDB, Amazon MSK Serverless, and Amazon MSK Connect | AWS Database Blog](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)). In the alpha implementation, store basic metadata such as the document's ID, source location (e.g. S3 path or URI), last modified timestamp, and any relevant attributes (title, author, etc.) in this JSON document. For example: 

```json
{
  "_id": "<document-id>",
  "source": "s3://bucket/path/to/file",
  "lastModified": "<timestamp>",
  "metadata": {
      "title": "...",
      "author": "...",
      "...": "..." 
  }
}
```  

This separation of concerns keeps the **crawl ledger** (Postgres) focused on crawl state, while DocumentDB stores the **content metadata** needed by downstream systems. Initially, the metadata schema can be minimal; as needs expand, additional fields or subdocuments can be added easily due to DocumentDB's schema-less nature ([[Stream data with Amazon DocumentDB, Amazon MSK Serverless, and Amazon MSK Connect | AWS Database Blog](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)). 

## Crawl Process

The system supports multiple crawl modes to ensure all documents are discovered and kept up-to-date:

- **Initial Full Crawl**: Perform a one-time full scan of the document repository to register all documents in the ledger. For example, list all files in the S3 bucket (or other storage) and populate the Postgres ledger with each document ID (setting status to "PENDING" or "NEW"). This guarantees the ledger knows about every document. After registration, each document ID is emitted into the Kafka pipeline for processing. The full crawl essentially bootstraps the system with an initial **baseline of documents**. (If available, use storage inventory tools or APIs for efficient listing, then batch insert into the ledger and/or produce to Kafka in chunks.)

- **Delta Crawls**: On a scheduled interval (e.g. nightly or hourly), run incremental crawls to catch any changes that might have been missed or to validate consistency. A delta crawl would query the source (e.g. list objects in S3 updated since the last crawl time) and find new or modified documents. These are then compared against the ledger’s last crawl timestamp. Any document that is new or whose modification timestamp is newer than the last crawl time in the ledger is **queued for crawling**. This keeps the system up-to-date even if some events were missed. Delta crawls are lighter-weight than a full re-scan – they only process recent changes. They update the ledger for any newly discovered documents and enqueue those for processing similar to the full crawl (but typically far fewer items).

- **Live Event-Driven Updates**: For real-time freshness, integrate **event-driven crawling** via Kafka. Enable the storage system (e.g. S3) to push notifications when documents change. For instance, configure S3 Event Notifications to an SQS queue, then use a **Kafka Connect SQS source connector** to stream those S3 events into Kafka ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)). Each such event contains a reference to the document (e.g. key/path and metadata like size or last modified). The Kafka topic (e.g. `document_changes`) will receive a message for every new or updated document. This event-driven pipeline allows near-immediate crawling of changes. **Important**: Only lightweight references/pointers are sent via Kafka – not the documents themselves – to keep the pipeline efficient ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)). The consuming crawl workers will use the pointer (e.g. S3 URI) to fetch the document or its metadata out-of-band (using S3 SDK or API) ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)). This approach ensures we don’t overload Kafka with large payloads, following best practices to send just a reference and fetch the actual file from the source when needed ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)).  

**Process Flow**:  
1. **Discovery**: Full crawl (or delta) registers documents in Postgres and emits their IDs to Kafka for processing. Concurrently, the event-driven channel captures new events in real-time via Kafka Connect and also feeds them into Kafka topics.  
2. **Fetching**: A crawl worker service (see Pipeline below) consumes document IDs from the Kafka topic. For each message, it retrieves the document’s latest metadata (and content if needed) from the source (e.g. calls S3 to get object metadata or content stream).  
3. **Processing**: The worker extracts relevant metadata (e.g. content type, size, updated fields, or parses content if required). For this alpha design, processing might be minimal (just gathering info).  
4. **Storage**: The system then updates DocumentDB with the new/updated metadata document (inserting if new or updating if it exists). It also updates the Postgres ledger: setting status to “SUCCESS”, updating last crawl time, clearing any error, etc., for the given document.  
5. **Iteration**: This continues for all messages. The system can handle messages from initial crawl, delta crawl, or live events uniformly through the Kafka pipeline.  

Using Kafka for the crawl process provides **buffering and scalability** – it decouples the producers of crawl events (full crawl job or S3 event connector) from the consumers (crawler workers). This means crawl throughput can scale by adding more consumer instances without affecting the upstream systems. It also provides ordering and durability of crawl tasks, ensuring none are lost even if a service restarts. The ledger in Postgres complements this by recording the definitive state and allowing recovery (for example, if the system restarts, it can check the ledger for any documents that are still pending or need retry). 

## Failure Handling and Retry Strategy

Robust failure handling guarantees that transient errors do not cause documents to be permanently missed:

- **Configurable Retries**: Implement a **retry policy** for crawl attempts. If a document crawl fails (e.g. network timeout fetching from S3, parsing error, etc.), the system should automatically retry it based on a configurable strategy. This strategy might include a maximum number of attempts (e.g. try 3 times) and a backoff delay (perhaps exponential or fixed interval) between attempts. The retry configuration can be stored in a config file or in the database (to allow updating without code changes). On failure, the crawl worker can either *immediately requeue* the document by producing a new message to the Kafka topic (with an incremented retry count in the message header), or update the ledger status to "RETRYING" and rely on a scheduler to reenqueue it after a delay. In an alpha implementation, a simple approach is to catch exceptions in the consumer, increment an in-memory attempt counter for that message, and if below the threshold, sleep for a short backoff and retry the processing before moving on. If the failure persists after max attempts, mark the document as failed.

- **Dead Letter Queue (DLQ)**: For documents that repeatedly fail or are deemed **unsuccessful after all retries**, employ a Dead Letter Queue. In Kafka, a DLQ is typically implemented as a separate topic that stores messages which could not be processed successfully ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)). The crawler service, after exhausting retries for a document, will produce the document’s reference (and error info) to a Kafka **DLQ topic** (e.g. `crawl_dead_letter`). It will also update the Postgres ledger status to "FAILED" and record the error. The DLQ allows operators or monitoring tools to inspect these problematic documents and decide on further action (manual intervention, bug fix, or later reprocessing). This design ensures no document is silently dropped; every failure is recorded for accountability ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20Dead%20Letter%20Queue%20,messages%20that%20are%20not%20processed)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=The%20Dead%20Letter%20Queue%20,messages%20that%20are%20not%20processed)) ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)). (In the future, one could set up a process to requeue DLQ items after some time or send alerts when the DLQ has entries.)

- **Monitoring and Hang Detection**: Include monitoring to detect if the crawl pipeline is **stuck or hanging**. Since we track each document’s status in the ledger, we can detect anomalies such as a document stuck in "IN_PROGRESS" for an unusually long time. A monitoring component (could be a simple scheduled job or script) can periodically scan the `crawl_ledger` for any entries marked "IN_PROGRESS" with a timestamp older than a certain threshold (e.g. no update for 30 minutes). If found, it can take corrective action: reset the status to "PENDING" for retry, or alert an administrator. Additionally, monitor the Kafka consumer lag and throughput. If the Kafka topic has messages that aren’t being consumed (lag increasing) or the consumers have stalled (no new offsets committed), that indicates a hang – triggering an alert or automated restart. Integration with monitoring tools (like Prometheus metrics on the crawler, or Kafka Connect metrics) can help identify these issues. Logging and distributed tracing (for example, using correlation IDs per crawl) could also assist in diagnosing stuck operations in the pipeline.  

In summary, the system’s failure handling ensures that transient issues are retried, and permanent failures are recorded and isolated. By adjusting retry counts and DLQ handling, we can tune reliability vs. timeliness. The monitoring safeguards prevent silent hangs by catching stuck cases so they can be fixed or retried.

## Kafka Integration Plan

**Role of Kafka**: Kafka serves as the central event bus for crawl tasks and results, enabling decoupling and scalability. The integration plan is as follows:

- **S3-to-Kafka Ingestion**: Leverage **Kafka Connect** to capture events from the document source. As mentioned, one approach is to configure S3 to send create/update notifications to SQS, and then use a **Kafka SQS Source Connector** to pipe those into Kafka ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)). Kafka Connect is the preferred approach here because it provides a reliable, managed pipeline for integration without writing custom glue code. The connector runs in a distributed mode and will continuously listen for new S3 events on the queue, converting them into Kafka messages (for example, JSON messages containing the S3 object key, bucket, event type, timestamp, etc.). This makes the crawl system **event-driven** – new or changed documents automatically generate messages that our crawl pipeline will consume.  

- **Kafka Topics Design**: Use separate Kafka topics to manage different stages of processing, which also allows independent scaling of pipeline steps. For an alpha implementation, you might start with a single topic (e.g. `crawl_tasks`) where each message includes the document ID or reference to crawl. All crawler workers consume from this topic and handle end-to-end processing. However, as the system grows, it can be beneficial to split stages. For example: 
  - `crawl_tasks` (input of raw document IDs to fetch)  
  - `crawl_fetched` (after retrieving content/metadata, to pass to next stage)  
  - `crawl_processed` (after extracting metadata and storing, for any post-processing or just as a completion log)  
Each stage can be a Kafka consumer group and optionally produce to the next topic. In alpha, we might implement the pipeline in one step, but designing topics this way from the start means we can insert new processing stages later (such as content parsing, text indexing, etc.) without a major redesign. Kafka will ensure order within partitions (so if the same document ID always hashes to the same partition, its events will be processed in sequence, which is useful for handling updates in order).  

- **Kafka Connect and Sinks**: In addition to the S3 source connector, consider using Kafka Connect sinks for output if it simplifies development. For instance, a **MongoDB sink connector** can read from a Kafka topic and write documents into DocumentDB (since DocumentDB is MongoDB-compatible) ([[Stream data with Amazon DocumentDB, Amazon MSK Serverless, and Amazon MSK Connect | AWS Database Blog](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=In%20this%20post%2C%20we%20discuss,Amazon%20MSK%20and%20Amazon%20DocumentDB)](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=In%20this%20post%2C%20we%20discuss,Amazon%20MSK%20and%20Amazon%20DocumentDB)). Similarly, a **JDBC sink connector** could write crawl status updates to Postgres. In practice, a custom consumer might handle the logic (because we may need to fetch content from S3 and then decide what to write), but using connectors for final writes is an option. The preferred plan is to use a **hybrid**: Kafka Connect for the straightforward parts (getting events in and possibly writing out to DocumentDB), and custom gRPC microservices for the parts that require custom logic (fetching from S3, determining crawl success/failure, etc.). This way, we maximize reuse of off-the-shelf components and minimize custom code.  

- **Exactly-once and Ordering**: Ensure the Kafka integration is configured for reliability. Use at-least-once processing by default (Kafka consumers that only commit the offset after successfully processing a message). This guarantees that if a worker crashes during processing, the message will be reprocessed after restart (which, combined with idempotent updates to the database, ensures eventual consistency). Kafka’s durability and retention settings can be tuned so that even if the Postgres or DocumentDB is down temporarily, messages accumulate and are processed once the downstream is available, without losing data. We also configure the Kafka producer (or connectors) with acks=all and enable idempotency for event production to avoid duplicate events on network failures.  

By using Kafka and Kafka Connect, the system achieves a **loosely coupled architecture** where adding new data sources or destinations is easier. For example, if later we have another repository or need to send data to a search index, we can plug in another connector or consumer with minimal impact on existing components. The Kafka-centric design thus forms the backbone of the crawl tracking system’s scalability and extensibility.

## gRPC Interface Design

Introduce a **gRPC service layer** as the system’s control plane for managing crawls and configurations. gRPC allows strongly-typed, high-performance RPC calls between clients (or orchestration tools) and the crawl system. We will define proto service definitions to cover the following functionalities:

- **Crawl Management Service** (e.g. `CrawlManager`): This service exposes methods to start or stop crawl jobs and to query or update crawl status. For example:
  - `StartFullCrawl(StartCrawlRequest) -> CrawlJobResponse`: Kicks off a full crawl on a specified source or data set. The request can include parameters like source identifier (which repository to crawl), crawl depth (if applicable), etc. The response might return a job ID or status.
  - `StartDeltaCrawl(DeltaCrawlRequest) -> CrawlJobResponse`: Similar, but for incremental crawl of recent changes.
  - `GetCrawlStatus(CrawlStatusRequest) -> CrawlStatus`: Returns progress info about an ongoing crawl job or overall system (e.g. how many documents crawled, how many pending, any errors).
  - `ListPendingDocuments(...) -> DocumentList`: Optionally, to retrieve which documents are still pending or failed (useful for monitoring or UI).
  - `UpdateDocumentStatus(StatusUpdateRequest) -> Ack`: Allows pipeline workers to report a status update for a specific document. (In practice, workers might update the Postgres directly, but having a gRPC call for it decouples the mechanism and can enforce access control or validation.)

- **Configuration Management Service** (could be part of the same service or separate): Manage crawl configurations, mappings, and connections:
  - `RegisterDataSource(DataSourceConfig) -> Ack`: Provide connection details (like S3 bucket names, credentials, or any API endpoints) for a new source of documents. This would store the config (likely in Postgres or a small config file) so the system knows about different repositories to crawl.
  - `UpdateMapping(MappingConfig) -> Ack`: Define how to map source-specific data to our system (for instance, mapping S3 object metadata fields to DocumentDB fields). For an alpha, this might not be fully dynamic, but having an RPC to update it allows changing metadata extraction rules without redeploying.
  - `SetRetryPolicy(RetryConfig) -> Ack`: Adjust retry and DLQ settings on the fly (e.g. increase max retries or change backoff strategy) – this could propagate to the crawler workers.

- **Health and Scaling Service**: Methods to help with monitoring and scaling:
  - `HealthCheck(Empty) -> HealthStatus`: to report system health (perhaps aggregated info like Kafka lag or DB connectivity).
  - `ScalePipelineStep(PipelineStepScaleRequest) -> Ack`: This could be used to **dynamically scale** pipeline components. For example, if the pipeline is containerized (in Kubernetes or similar), this RPC could be implemented to call an orchestrator or send a command to spin up/down certain worker instances. In alpha, we might not implement an automatic scaler, but the interface can be defined for future use. The request would specify which pipeline step (e.g. "fetcher", "processor") and the desired instance count or scale factor.

**gRPC Service Definition Example (Pseudo-Proto)**:  
```proto
service CrawlManager {
  rpc StartFullCrawl(FullCrawlRequest) returns (CrawlJobResponse);
  rpc StartDeltaCrawl(DeltaCrawlRequest) returns (CrawlJobResponse);
  rpc GetCrawlStatus(CrawlStatusRequest) returns (CrawlStatus);
  rpc UpdateDocumentStatus(DocumentStatusUpdate) returns (Ack);
  rpc RegisterDataSource(DataSourceConfig) returns (Ack);
  rpc ManagePipelineScale(PipelineScaleRequest) returns (Ack);
}
```
*(Plus message definitions for the request/response types mentioned.)*  

The gRPC interface allows external systems (or admin CLI/GUI) to **control the crawler** without direct database or Kafka access. For example, an operator can call `StartFullCrawl` via gRPC to initiate a new crawl cycle, or query `GetCrawlStatus` to present progress in a dashboard. The interface can also be used by the pipeline internally: in a more service-oriented design, the crawler workers might call `UpdateDocumentStatus` on the gRPC service instead of writing to Postgres directly – the gRPC service would then update the ledger. This indirection could be helpful for centralizing logic (like all DB writes go through one service) and validating data, though it may add slight overhead. In an alpha implementation, one could also bypass gRPC for internal updates and write to Postgres directly for simplicity, but having the service definition means we have the option to enforce rules via that API. 

**Security & Load**: gRPC communication can be secured with TLS and authentication (especially since these calls could manage critical operations). We will implement proper auth on these admin interfaces. Additionally, gRPC supports streaming responses, which we might use for status updates (e.g. a `StreamCrawlLogs` method could stream crawl events or progress continuously to a client). This isn’t core to the design but is a nice extensibility point for real-time monitoring.

Finally, by defining a gRPC API, we make the system **language-agnostic** for integration – any client that can use protocol buffers can interact with the crawler (useful if, say, other microservices need to trigger crawls or get status). The gRPC interface forms the **control plane** whereas Kafka and the processing pipeline form the **data plane** of the crawl system.

## Dynamic Scaling of Pipeline

The combination of Kafka and microservices means each stage of the crawl pipeline can be scaled horizontally. To scale up throughput, one can simply increase the number of instances of a given consumer (they will automatically partition the work via the Kafka consumer group mechanism). For example, if the fetching stage is the bottleneck, deploy more fetcher instances to consume from the `crawl_tasks` topic in parallel. Kafka will distribute partitions among them. Because our design keeps each message self-contained (just needing the doc ID and the ability to fetch from S3), new consumers can start processing different documents independently. This **stateless worker model** (all state persisted in databases and Kafka) is what enables easy scaling out. Scaling down is equally straightforward: consumers can be removed and Kafka will redistribute partitions to the remaining instances.

The gRPC `ManagePipelineScale` (or similar) method could interface with an orchestrator to automate this. In practice, one might integrate with Kubernetes Horizontal Pod Autoscaler (HPA) or a custom script. In an alpha release, manual scaling (via deployment configs) is fine, but the system should be designed with this elasticity in mind. 

Moreover, pipeline steps can be **decoupled** as mentioned. If in the future we separate the pipeline into fetchers and processors (with an intermediate topic), we can scale those tiers independently. For instance, if processing (like content analysis) is CPU-intensive, we allocate more pods to that step than to the fetching step which might be I/O-bound. This modular scaling ensures efficient resource usage.

## Deliverables Summary

To implement the above design, we will produce the following deliverables:

- **gRPC Service Definitions**: Proto files defining the `CrawlManager` service with RPCs for starting crawls, updating status, managing configurations, and scaling controls. This will include message types for crawl requests, status reports, data source configs, etc., to support the control functionality described. These definitions will serve as the contract for any client or internal component interacting with the crawl system over gRPC.

- **PostgreSQL Schema**: SQL DDL for the crawl ledger database. This will define tables (such as `crawl_ledger`) and possibly related tables (like a `crawl_job` table to track batch crawl runs, or a `crawl_history` for attempt logs if needed). The schema will capture document state, last crawl time, statuses, retry counts, and will be optimized with appropriate indexes (e.g. index on status for quickly finding pending or failed documents). An initial schema was outlined above and will be refined in the deliverable.

- **DocumentDB Collections Schema**: A description of the collections and JSON structure used in DocumentDB to store document metadata. While DocumentDB is schema-flexible, we will provide a schema sample or JSON model for how documents are stored (the fields and nesting used for metadata). This includes specifying the primary key (_id as doc ID) and any important fields we plan to store initially. Also, guidelines for expanding the schema (e.g. adding new metadata fields) will be included to ensure consistency as the system grows.

- **Kafka Integration Plan**: A configuration and architecture document detailing how Kafka is used in the system. This will cover the setup of Kafka topics (`crawl_tasks`, etc.), the use of Kafka Connect for S3->Kafka (using SQS notifications) ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)), and any Kafka Connect sinks (MongoDB/DocumentDB sink connector configuration for writing to DocumentDB, and/or JDBC sink for Postgres if we use it). It will also describe the message format (likely JSON or Avro schema for the crawl event message that includes doc ID, maybe event type and timestamp). This plan ensures the event-driven ingestion is clearly defined and reproducible. It also enumerates consumer groups (for each pipeline stage) and how offset management and partitioning are handled.

- **Retry & Failure Handling Strategy**: Documentation of the retry policy and DLQ handling. This will include the configurable parameters (max retries, backoff strategy) and how they can be adjusted. It will also outline the DLQ topic usage ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)), what gets put on the DLQ (message structure containing doc ID and error details), and how operators can reprocess or inspect DLQ entries. Additionally, the monitoring approach for hung processes will be described – e.g. a scheduled script or a Prometheus alert that watches for stalled statuses. This part of the deliverable ensures that the team and system operators know how the system responds to failures and what levers are available to control that.

By delivering the above components, we create a well-structured yet **extensible system** for large-scale document crawling. The design emphasizes simplicity for the alpha release (only essential features, reuse of Kafka Connect, etc.) while laying the groundwork for future scaling and enhancements. Each piece (database schema, gRPC API, Kafka pipeline) can evolve, but together they provide a reliable mechanism to track crawls, manage retries and failures, and integrate new data sources or processing steps as the project grows. The result will be a robust crawl tracking system that can handle increasing load by scaling out and can be extended with minimal refactoring, fulfilling the goals of scalability and reliability. 

**Sources:** 

 ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=3)) ([[amazon s3 - Get event/message on Kafka when new file on S3 - Stack Overflow](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)](https://stackoverflow.com/questions/71964138/get-event-message-on-kafka-when-new-file-on-s3#:~:text=For%20instance%2C%20you%20can%20choose,that%20react%20to%20this%20events)) (Event-driven S3 integration via Kafka Connect, sending only references to documents)  
 ([[Stream data with Amazon DocumentDB, Amazon MSK Serverless, and Amazon MSK Connect | AWS Database Blog](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)](https://aws.amazon.com/blogs/database/stream-data-with-amazon-documentdb-amazon-msk-serverless-and-amazon-msk-connect/#:~:text=Document%20databases%20like%20Amazon%20DocumentDB,DocumentDB%20for%20various%20use%20cases)) (Using Amazon DocumentDB for scalable, schema-flexible JSON storage of document data)  
 ([[Error Handling via Dead Letter Queue in Apache Kafka - Kai Waehner](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)](https://www.kai-waehner.de/blog/2022/05/30/error-handling-via-dead-letter-queue-in-apache-kafka/#:~:text=Alternatives%20for%20a%20Dead%20Letter,Queue%20in%20Apache%20Kafka)) (Dead Letter Queue in Kafka as a separate topic for unprocessable messages)