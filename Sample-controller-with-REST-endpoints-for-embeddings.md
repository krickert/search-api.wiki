```java
package com.example.controller;

import io.micronaut.core.annotation.Introspected;
import io.micronaut.core.type.Argument;
import io.micronaut.http.MediaType;
import io.micronaut.http.annotation.*;
import io.micronaut.serde.Encoder;
import io.micronaut.serde.Serializer;
import io.micronaut.serde.annotation.Serdeable;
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
    public record EmbeddingRequest(List<String> texts, String text) {}

    @Introspected
    @Serdeable.Serializable
    public record MultiEmbeddingResponse(List<float[]> embeddings) {}

    @Introspected
    @Serdeable.Serializable
    public record SingleEmbeddingResponse(float[] embedding) {}

    public static class FloatArraySerializer implements Serializer<float[]> {
        private static final ThreadLocal<DecimalFormat> formatter = ThreadLocal.withInitial(() -> {
            DecimalFormat df = new DecimalFormat("0.0000000000");
            df.setGroupingUsed(false);
            return df;
        });

        @Override
        public void serialize(Encoder encoder,
                              EncoderContext context,
                              Argument<? extends float[]> type,
                              float[] values) throws IOException {
            Encoder arrayEncoder = encoder.encodeArray(type);
            DecimalFormat df = formatter.get();
            for (float value : values) {
                arrayEncoder.encodeFloat(Float.parseFloat(df.format(value)));
            }
            arrayEncoder.finishStructure();
        }
    }

    public static class FloatArrayListSerializer implements Serializer<List<float[]>> {
        private static final FloatArraySerializer floatArraySerializer = new FloatArraySerializer();

        @Override
        public void serialize(Encoder encoder,
                              EncoderContext context,
                              Argument<? extends List<float[]>> type,
                              List<float[]> list) throws IOException {
            Encoder arrayEncoder = encoder.encodeArray(type);
            for (float[] array : list) {
                floatArraySerializer.serialize(arrayEncoder, context, Argument.of(float[].class), array);
            }
            arrayEncoder.finishStructure();
        }
    }

    private static final ThreadLocal<DecimalFormat> formatter = ThreadLocal.withInitial(() -> {
        DecimalFormat df = new DecimalFormat("0.0000000000");
        df.setGroupingUsed(false);
        return df;
    });
}
```
