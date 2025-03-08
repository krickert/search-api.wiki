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