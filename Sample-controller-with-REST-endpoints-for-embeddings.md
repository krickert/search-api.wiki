```java
package com.example.controller;

import com.fasterxml.jackson.annotation.JsonProperty;
import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializerProvider;
import com.fasterxml.jackson.databind.annotation.JsonSerialize;
import io.micronaut.core.annotation.Introspected;
import io.micronaut.serde.annotation.Serdeable;
import io.micronaut.http.MediaType;
import io.micronaut.http.annotation.*;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.media.*;
import io.swagger.v3.oas.annotations.parameters.*;
import io.swagger.v3.oas.annotations.responses.*;
import jakarta.inject.Inject;

import java.io.IOException;
import java.text.DecimalFormat;
import java.util.*;

@Controller("/api/embeddings")
public class EmbeddingController {

    private final EmbeddingService embeddingService;

    @Inject
    public EmbeddingController(EmbeddingService embeddingService) {
        this.embeddingService = embeddingService;
    }

    @Operation(summary = "Get embeddings by JSON POST",
        description = "Submit JSON with either 'texts' (array of strings) or 'text' (single string).")
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(oneOf = {MultiEmbeddingResponse.class, SingleEmbeddingResponse.class})))
    @Post(consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public Object getEmbeddingsFromJson(@Body EmbeddingRequest request) {
        if (request.texts() != null && !request.texts().isEmpty()) {
            List<float[]> embeddings = embeddingService.getEmbeddings(request.texts());
            return new MultiEmbeddingResponse(embeddings);
        } else if (request.text() != null) {
            float[] embedding = embeddingService.getEmbedding(request.text());
            return new SingleEmbeddingResponse(embedding);
        } else {
            throw new IllegalArgumentException("Request must contain either 'texts' or 'text'");
        }
    }

    @Operation(summary = "Get embeddings via GET",
        description = "Use multiple 'text' query params for multiple texts or a single 'text' for one.")
    @Parameters({
        @Parameter(name = "text", description = "Text(s) to embed", required = true, schema = @Schema(type = "string"))
    })
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(oneOf = {MultiEmbeddingResponse.class, SingleEmbeddingResponse.class})))
    @Get(produces = MediaType.APPLICATION_JSON)
    public Object getEmbeddingsFromQuery(@QueryValue("text") List<String> texts) {
        if (texts.size() == 1) {
            float[] embedding = embeddingService.getEmbedding(texts.getFirst());
            return new SingleEmbeddingResponse(embedding);
        } else {
            List<float[]> embeddings = embeddingService.getEmbeddings(texts);
            return new MultiEmbeddingResponse(embeddings);
        }
    }

    @Introspected
    @Serdeable.Deserializable
    public record EmbeddingRequest(
        @JsonProperty("texts") List<String> texts,
        @JsonProperty("text") String text
    ) {}

    @Introspected
    @Serdeable.Serializable
    public record MultiEmbeddingResponse(
        @JsonProperty("embeddings")
        @JsonSerialize(using = FloatArrayListSerializer.class)
        List<float[]> embeddings
    ) {}

    @Introspected
    @Serdeable.Serializable
    public record SingleEmbeddingResponse(
        @JsonProperty("embedding")
        @JsonSerialize(using = FloatArraySerializer.class)
        float[] embedding
    ) {}

    public static class FloatArraySerializer extends JsonSerializer<float[]> {
        private static final ThreadLocal<DecimalFormat> formatter =
            ThreadLocal.withInitial(() -> {
                DecimalFormat df = new DecimalFormat("0.0000000000");
                df.setGroupingUsed(false);
                return df;
            });

        @Override
        public void serialize(float[] values, JsonGenerator gen, SerializerProvider serializers) throws IOException {
            gen.writeStartArray();
            DecimalFormat df = formatter.get();
            for (float value : values) {
                gen.writeNumber(df.format(value));
            }
            gen.writeEndArray();
        }
    }

    public static class FloatArrayListSerializer extends JsonSerializer<List<float[]>> {
        private static final FloatArraySerializer floatArraySerializer = new FloatArraySerializer();

        @Override
        public void serialize(List<float[]> list, JsonGenerator gen, SerializerProvider serializers) throws IOException {
            gen.writeStartArray();
            for (float[] array : list) {
                floatArraySerializer.serialize(array, gen, serializers);
            }
            gen.writeEndArray();
        }
    }
}
```
