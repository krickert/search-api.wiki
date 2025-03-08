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

    @Operation(summary = "Get single embedding (predict) via GET",
        description = "Use a single 'text' query param to get one embedding.")
    @Parameter(name = "text", description = "Single text to embed", required = true)
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = SingleEmbeddingResponse.class)))
    @Get(uri = "/predict", produces = MediaType.APPLICATION_JSON)
    public SingleEmbeddingResponse predict(@QueryValue("text") String text) {
        float[] embedding = embeddingService.getEmbedding(text);
        return new SingleEmbeddingResponse(embedding);
    }

    @Operation(summary = "Get batch embeddings (batchPredict) via GET",
        description = "Use multiple 'text' query params to get multiple embeddings.")
    @Parameter(name = "text", description = "Texts to embed", required = true)
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = MultiEmbeddingResponse.class)))
    @Get(uri = "/batchPredict", produces = MediaType.APPLICATION_JSON)
    public MultiEmbeddingResponse batchPredict(@QueryValue("text") List<String> texts) {
        List<float[]> embeddings = embeddingService.getEmbeddings(texts);
        return new MultiEmbeddingResponse(embeddings);
    }

    @Operation(summary = "Get single embedding (predict) via JSON POST",
        description = "Submit JSON with a single 'text' to get one embedding.")
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = SingleEmbeddingResponse.class)))
    @Post(uri = "/predict", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public SingleEmbeddingResponse predictJson(@Body SingleTextRequest request) {
        float[] embedding = embeddingService.getEmbedding(request.text());
        return new SingleEmbeddingResponse(embedding);
    }

    @Operation(summary = "Get batch embeddings via JSON POST",
        description = "Submit JSON with 'texts' (array of strings) to get multiple embeddings.")
    @ApiResponse(content = @Content(mediaType = MediaType.APPLICATION_JSON, schema = @Schema(implementation = MultiEmbeddingResponse.class)))
    @Post(uri = "/batchPredict", consumes = MediaType.APPLICATION_JSON, produces = MediaType.APPLICATION_JSON)
    public MultiEmbeddingResponse batchPredictJson(@Body BatchEmbeddingRequest request) {
        List<float[]> embeddings = embeddingService.getEmbeddings(request.texts());
        return new MultiEmbeddingResponse(embeddings);
    }

    @Introspected
    @Serdeable.Deserializable
    public record EmbeddingRequest(List<String> texts, String text) {}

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
}
```