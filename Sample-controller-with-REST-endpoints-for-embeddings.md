```java
package com.example.controller;

import io.micronaut.core.annotation.Introspected;
import io.micronaut.http.MediaType;
import io.micronaut.http.annotation.*;
import io.micronaut.serde.annotation.Serdeable;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.*;
import io.swagger.v3.oas.annotations.parameters.Parameter;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import jakarta.inject.Inject;

import java.util.List;

@Controller("/api/embeddings")
public class EmbeddingController {

    private final EmbeddingService embeddingService;

    @Inject
    public EmbeddingController(EmbeddingService embeddingService) {
        this.embeddingService = embeddingService;
    }

    @Operation(summary = "Get single embedding via GET",
        description = "Provide a single 'text' query parameter to receive one embedding.")
    @Get(uri = "/predict", produces = MediaType.APPLICATION_JSON)
    public SingleEmbeddingResponse predict(@QueryValue("text") String text) {
        float[] embedding = embeddingService.getEmbedding(text);
        return new SingleEmbeddingResponse(embedding);
    }

    @Operation(summary = "Get batch embeddings via GET",
        description = "Provide multiple 'text' query parameters to receive multiple embeddings.")
    @Get(uri = "/batchPredict", produces = MediaType.APPLICATION_JSON)
    public MultiEmbeddingResponse batchPredict(@QueryValue("text") List<String> texts) {
        List<float[]> embeddings = embeddingService.getEmbeddings(texts);
        return new MultiEmbeddingResponse(embeddings);
    }

    @Operation(summary = "Get single embedding via JSON POST",
        description = "Submit JSON with a single 'text' to get one embedding.")
    @Post(uri = "/predict", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public SingleEmbeddingResponse predictJson(@Body SingleTextRequest request) {
        float[] embedding = embeddingService.getEmbedding(request.text());
        return new SingleEmbeddingResponse(embedding);
    }

    @Operation(summary = "Get batch embeddings via JSON POST",
        description = "Submit JSON with 'texts' (array of strings) to get multiple embeddings.")
    @Post(uri = "/batchPredict", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public MultiEmbeddingResponse batchPredictJson(@Body MultiTextRequest request) {
        List<float[]> embeddings = embeddingService.getEmbeddings(request.texts());
        return new MultiEmbeddingResponse(embeddings);
    }

    @Introspected
    @Serdeable.Deserializable
    public record SingleTextRequest(String text) {}

    @Introspected
    @Serdeable.Deserializable
    public record MultiTextRequest(List<String> texts) {}

    @Introspected
    @Serdeable.Serializable
    public record MultiEmbeddingResponse(List<float[]> embeddings) {}

    @Introspected
    @Serdeable.Serializable
    public record SingleEmbeddingResponse(float[] embedding) {}
}
```


Example controller to thread out stuff:

```java
package com.example.controller;

import io.micronaut.core.annotation.Introspected;
import io.micronaut.http.MediaType;
import io.micronaut.http.annotation.*;
import io.micronaut.serde.annotation.Serdeable;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import jakarta.inject.Inject;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;
import reactor.core.scheduler.Schedulers;

import java.util.List;
import java.util.Optional;

@Controller("/api/chunker")
public class ChunkerController {

    private static final Logger LOG = LoggerFactory.getLogger(ChunkerController.class);
    private final ChunkerService chunkerService;

    @Inject
    public ChunkerController(ChunkerService chunkerService) {
        this.chunkerService = chunkerService;
    }

    @Operation(summary = "Chunk a single document",
        description = "Provide a single text to chunk into smaller segments.")
    @ApiResponse(description = "Returns chunked segments of the input text.")
    @Post(uri = "/chunk", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public ChunkResponse chunk(@Body @Valid SingleTextRequest request,
                               @QueryValue @Min(11) Optional<Integer> chunkSize,
                               @QueryValue @Min(0) Optional<Integer> overlap) {
        int finalChunkSize = resolveParameter("chunkSize", chunkSize, request.chunkSize(), 500); // Default to 500
        int finalOverlap = resolveParameter("overlap", overlap, request.overlap(), 100); // Default to 100
        List<String> chunks = chunkerService.chunk(request.text(), finalChunkSize, finalOverlap);
        return new ChunkResponse(chunks);
    }

    @Operation(summary = "Chunk multiple documents with reactive backpressure",
        description = "Chunk multiple texts concurrently with a maximum of 5 concurrent chunking operations.")
    @ApiResponse(description = "Returns chunked segments for each input text.")
    @Post(uri = "/batchChunk", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public Flux<ChunkResponse> batchChunk(@Body @Valid MultiTextRequest request,
                                          @QueryValue @Min(11) Optional<Integer> chunkSize,
                                          @QueryValue @Min(0) Optional<Integer> overlap) {
        int finalChunkSize = resolveParameter("chunkSize", chunkSize, request.chunkSize(), 500); // Default to 500
        int finalOverlap = resolveParameter("overlap", overlap, request.overlap(), 100); // Default to 100
        return Flux.fromIterable(request.texts())
            .flatMap(text -> Mono.fromCallable(() -> chunkerService.chunk(text, finalChunkSize, finalOverlap))
                    .subscribeOn(Schedulers.boundedElastic())
                    .map(ChunkResponse::new),
                5 // Limit concurrency to 5
            );
    }

    @Operation(summary = "Chunk a single document via GET",
        description = "Provide a single text to chunk into smaller segments.")
    @ApiResponse(description = "Returns chunked segments of the input text.")
    @Get(uri = "/chunk", produces = MediaType.APPLICATION_JSON)
    public ChunkResponse chunkGet(@QueryValue String text,
                                  @QueryValue @Min(11) Optional<Integer> chunkSize,
                                  @QueryValue @Min(0) Optional<Integer> overlap) {
        int finalChunkSize = chunkSize.orElse(500); // Default to 500
        int finalOverlap = overlap.orElse(100); // Default to 100
        List<String> chunks = chunkerService.chunk(text, finalChunkSize, finalOverlap);
        return new ChunkResponse(chunks);
    }

    @Operation(summary = "Chunk multiple documents via GET with reactive backpressure",
        description = "Chunk multiple texts concurrently with a maximum of 5 concurrent chunking operations.")
    @ApiResponse(description = "Returns chunked segments for each input text.")
    @Get(uri = "/batchChunk", produces = MediaType.APPLICATION_JSON)
    public Flux<ChunkResponse> batchChunkGet(@QueryValue List<String> texts,
                                             @QueryValue @Min(11) Optional<Integer> chunkSize,
                                             @QueryValue @Min(0) Optional<Integer> overlap) {
        int finalChunkSize = chunkSize.orElse(500); // Default to 500
        int finalOverlap = overlap.orElse(100); // Default to 100
        return Flux.fromIterable(texts)
            .flatMap(text -> Mono.fromCallable(() -> chunkerService.chunk(text, finalChunkSize, finalOverlap))
                    .subscribeOn(Schedulers.boundedElastic())
                    .map(ChunkResponse::new),
                5 // Limit concurrency to 5
            );
    }

    private int resolveParameter(String paramName, Optional<Integer> queryParam, Optional<Integer> bodyParam, int defaultValue) {
        if (queryParam.isPresent() && bodyParam.isPresent()) {
            LOG.warn("Both query parameter and body parameter are set for '{}'. Using query parameter value: {}", paramName, queryParam.get());
        }
        return queryParam.orElse(bodyParam.orElse(defaultValue));
    }

    @Introspected
    @Serdeable.Deserializable
    public record SingleTextRequest(String text,
                                    @Min(11) Optional<Integer> chunkSize,
                                    @Min(0) Optional<Integer> overlap) {}

    @Introspected
    @Serdeable.Deserializable
    public record MultiTextRequest(List<String> texts,
                                   @Min(11) Optional<Integer> chunkSize,
                                   @Min(0) Optional<Integer> overlap) {}

    @Introspected
    @Serdeable.Serializable
    public record ChunkResponse(List<String> chunks) {}
}
```