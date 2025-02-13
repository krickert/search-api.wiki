Below is an example of how you might set up a generic Micronaut application that exposes a gRPC service (with a streaming “forward” method) and also uses Kafka for both output‐routing and for receiving messages that are “forwarded” by the same service logic. (In production you’d likely split things into separate files and add more production‐grade error handling, configuration, logging, etc.) 

In this example we assume you have a proto file for your index document (shown below) and a separate proto file that defines the “Pipe” message (which bundles the index document, configuration, and one or more routes) along with the gRPC service definition.

---

### 1. Define the Protobufs

**`index_document.proto`**  
*(This is your provided sample – note that it lives in package `com.krickert.search.model.document`.)*

```protobuf
syntax = "proto3";
package com.krickert.search.model.document;
option java_multiple_files = true;
import "google/protobuf/timestamp.proto";
import "google/protobuf/struct.proto";

message IndexDocument {
  string id = 1;
  string title = 2;
  string body = 3;
  repeated string keywords = 4;
  google.protobuf.Timestamp creation_date = 5;
  google.protobuf.Timestamp last_updated_date = 6;
  google.protobuf.Struct custom_data = 7;
}
```

**`pipeline.proto`**  
*(This file defines our “Pipe” object, a simple enum for route types, and the PipelineService with two methods: a streaming “forward” and a non-streaming “getOutput” for testing.)*

```protobuf
syntax = "proto3";
package com.example.pipeline;

import "google/protobuf/struct.proto";
import "com/krickert/search/model/document.proto"; // Reference to your index document proto

enum RouteType {
  UNKNOWN = 0;
  NULL_TERMINATION = 1;
  KAFKA = 2;
  GRPC = 3;
}

message Route {
  RouteType routeType = 1;
  // For Kafka: the topic name; for gRPC: the endpoint tag or destination identifier.
  string destination = 2;
}

message Pipe {
  com.krickert.search.model.document.IndexDocument indexDocument = 1;
  // Generic configuration options (key/value pairs)
  map<string, string> config = 2;
  // One or more routes (e.g. send to Kafka, then to gRPC, etc.)
  repeated Route routes = 3;
}

message PipeResponse {
  bool success = 1;
  // An optional error message
  string errorMessage = 2;
  // List of routes that failed to forward
  repeated Route failedRoutes = 3;
}

service PipelineService {
  // A bidirectional streaming call
  rpc forward(stream Pipe) returns (stream PipeResponse);
  // A simple call that returns the output of this pipe step
  rpc getOutput(Pipe) returns (PipeResponse);
}
```

After compiling your protos with the Micronaut gRPC plugin, you’ll have generated Java classes (e.g. `Pipe`, `Route`, `PipeResponse`, and `PipelineServiceGrpc`).

---

### 2. Implement the gRPC Service

Below is a sample service implementation that “processes” a Pipe by iterating through its routes. For each route, it either:
- Forwards the message to a Kafka topic (using a Kafka client),
- Forwards it to a gRPC endpoint (using an injected gRPC client/stub), or
- Does nothing if the route type is `NULL_TERMINATION`.

If any route fails, we catch the exception and record the failed route. Optionally, we then try to forward the same message to a backup Kafka topic.

> **Note:** In this example, both the streaming `forward` and the non-streaming `getOutput` methods call the same private `processPipe` method.

```java
// PipelineServiceImpl.java
package com.example.pipeline;

import io.grpc.stub.StreamObserver;
import io.micronaut.configuration.grpc.server.GrpcService;
import jakarta.inject.Inject;
import java.util.List;

@GrpcService
public class PipelineServiceImpl extends PipelineServiceGrpc.PipelineServiceImplBase {

    @Inject
    KafkaForwarder kafkaForwarder;

    @Inject
    GrpcForwarder grpcForwarder;

    @Override
    public StreamObserver<Pipe> forward(StreamObserver<PipeResponse> responseObserver) {
        return new StreamObserver<Pipe>() {
            @Override
            public void onNext(Pipe pipe) {
                PipeResponse response = processPipe(pipe);
                responseObserver.onNext(response);
            }

            @Override
            public void onError(Throwable t) {
                // Log error as needed and propagate the error
                responseObserver.onError(t);
            }

            @Override
            public void onCompleted() {
                responseObserver.onCompleted();
            }
        };
    }

    @Override
    public void getOutput(Pipe request, StreamObserver<PipeResponse> responseObserver) {
        PipeResponse response = processPipe(request);
        responseObserver.onNext(response);
        responseObserver.onCompleted();
    }

    private PipeResponse processPipe(Pipe pipe) {
        PipeResponse.Builder responseBuilder = PipeResponse.newBuilder();
        List<Route> routes = pipe.getRoutesList();

        for (Route route : routes) {
            try {
                switch (route.getRouteType()) {
                    case KAFKA:
                        kafkaForwarder.forwardToKafka(pipe, route);
                        break;
                    case GRPC:
                        grpcForwarder.forwardToGrpc(pipe, route);
                        break;
                    case NULL_TERMINATION:
                        // Do nothing: this route terminates forwarding.
                        break;
                    default:
                        throw new IllegalArgumentException("Unsupported route type: " + route.getRouteType());
                }
            } catch (Exception e) {
                // Record the failed route (and log the error)
                responseBuilder.addFailedRoutes(route);
                // Optionally: forward the same pipe to a backup Kafka topic for reprocessing
                try {
                    kafkaForwarder.forwardToBackup(pipe, route);
                } catch (Exception backupEx) {
                    // Log backup failure if needed
                }
            }
        }

        boolean success = responseBuilder.getFailedRoutesCount() == 0;
        responseBuilder.setSuccess(success);
        if (!success) {
            responseBuilder.setErrorMessage("Some routes failed during processing.");
        }
        return responseBuilder.build();
    }
}
```

---

### 3. Implement the Kafka Forwarder

The `KafkaForwarder` uses an injected Kafka client (here defined by the interface `KafkaForwarderClient`) to send messages. The `forwardToKafka` method sends the message to the topic specified in the route’s `destination` field. There’s also an example method for sending to a backup topic if the primary route fails.

```java
// KafkaForwarder.java
package com.example.pipeline;

import jakarta.inject.Inject;
import jakarta.inject.Singleton;

@Singleton
public class KafkaForwarder {

    @Inject
    KafkaForwarderClient kafkaForwarderClient;

    public void forwardToKafka(Pipe pipe, Route route) {
        // The 'destination' field contains the Kafka topic name.
        String topic = route.getDestination();
        kafkaForwarderClient.send(topic, pipe);
    }

    public void forwardToBackup(Pipe pipe, Route route) {
        // Use a backup topic (e.g. prefix with "backup-") for reprocessing failed messages.
        String backupTopic = "backup-" + route.getDestination();
        kafkaForwarderClient.send(backupTopic, pipe);
    }
}
```

The Kafka client interface is defined as follows. (Micronaut supports dynamic topic names by passing the topic as a method parameter.)

```java
// KafkaForwarderClient.java
package com.example.pipeline;

import io.micronaut.configuration.kafka.annotation.KafkaClient;

@KafkaClient
public interface KafkaForwarderClient {
    // This method sends a Pipe message to the given topic.
    void send(String topic, Pipe pipe);
}
```

---

### 4. Implement the gRPC Forwarder

In this example the `GrpcForwarder` uses a gRPC client stub to forward the Pipe message to another gRPC endpoint. In a real application you might maintain a registry of stubs (keyed by the destination tag) so that each route’s destination is handled appropriately. Here we demonstrate a simple call to the `getOutput` method on a stub.

```java
// GrpcForwarder.java
package com.example.pipeline;

import io.grpc.ManagedChannel;
import io.grpc.ManagedChannelBuilder;
import jakarta.inject.Singleton;
import jakarta.inject.Inject;

@Singleton
public class GrpcForwarder {

    // For demonstration we create a single stub.
    // In practice, you may want to select the stub based on route.getDestination().
    private final PipelineServiceGrpc.PipelineServiceBlockingStub stub;

    @Inject
    public GrpcForwarder() {
        // Create a channel to the destination gRPC service (address could be externalized to config)
        ManagedChannel channel = ManagedChannelBuilder.forAddress("localhost", 50051)
                .usePlaintext()
                .build();
        this.stub = PipelineServiceGrpc.newBlockingStub(channel);
    }

    public void forwardToGrpc(Pipe pipe, Route route) {
        // In a real-world scenario, use route.getDestination() to choose the correct stub.
        // Here we simply call the getOutput method and ignore the response.
        stub.getOutput(pipe);
    }
}
```

---

### 5. Listen for Incoming Kafka Messages

Finally, you can have a Kafka listener that receives Pipe messages (e.g. from an “input” topic) and then processes them using the same service logic. This allows the same code to be used whether the message comes in over gRPC or via Kafka.

```java
// PipelineKafkaListener.java
package com.example.pipeline;

import io.grpc.stub.StreamObserver;
import io.micronaut.configuration.kafka.annotation.KafkaListener;
import io.micronaut.configuration.kafka.annotation.Topic;
import jakarta.inject.Inject;
import jakarta.inject.Singleton;

@KafkaListener(groupId = "pipe-group")
@Singleton
public class PipelineKafkaListener {

    @Inject
    PipelineServiceImpl pipelineService;

    @Topic("input-pipe")
    public void receive(Pipe pipe) {
        // Process the pipe using the same logic as in the gRPC service.
        pipelineService.getOutput(pipe, new StreamObserver<PipeResponse>() {
            @Override
            public void onNext(PipeResponse response) {
                // For example, log the response or perform additional processing.
            }

            @Override
            public void onError(Throwable t) {
                // Log error as needed.
            }

            @Override
            public void onCompleted() {
                // Completion logic if needed.
            }
        });
    }
}
```

---

### Summary

This code sample shows:

- A **gRPC service** exposing a streaming `forward` method and a non-streaming `getOutput` method.
- A **Pipe object** that contains an index document, configuration, and one or more routes.
- Forwarding logic that, based on each route’s type, sends the message to a Kafka topic or makes a gRPC call.
- Error handling that records which routes fail and optionally attempts a backup (e.g. by sending to a backup Kafka topic).
- A **Kafka listener** that feeds messages into the same processing logic as the gRPC endpoint.

You can further refine this sample by externalizing configuration (for destination addresses, backup topics, etc.), implementing richer error handling and retry logic, and adding proper logging and metrics as needed.