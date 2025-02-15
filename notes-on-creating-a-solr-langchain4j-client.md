Below is an example implementation that follows the same interface as the OpenSearch plugin—but uses Apache Solr instead. In this example, we use SolrJ (Solr’s Java client) to add documents (with embedding vectors, text, and metadata) to a Solr core and perform a simple k‑NN search using Solr’s built‑in dense vector capabilities. (Note that you may need to configure your Solr schema to include a field for your dense vectors—e.g. a field of type knn_vector.) 

Adjust the code as needed (for example, error handling, conversion of your Embedding and TextSegment objects, and proper parsing of Solr’s search response). Also, you’ll likely need to adapt the vector–to–string conversion and query syntax depending on your Solr version and configuration.

---

```java
package dev.langchain4j.store.embedding.solr;

import dev.langchain4j.data.document.Metadata;
import dev.langchain4j.data.embedding.Embedding;
import dev.langchain4j.data.segment.TextSegment;
import dev.langchain4j.store.embedding.EmbeddingMatch;
import dev.langchain4j.store.embedding.EmbeddingSearchRequest;
import dev.langchain4j.store.embedding.EmbeddingSearchResult;
import dev.langchain4j.store.embedding.EmbeddingStore;
import org.apache.solr.client.solrj.SolrClient;
import org.apache.solr.client.solrj.SolrQuery;
import org.apache.solr.client.solrj.impl.HttpSolrClient;
import org.apache.solr.client.solrj.response.QueryResponse;
import org.apache.solr.common.SolrDocument;
import org.apache.solr.common.SolrDocumentList;
import org.apache.solr.common.SolrInputDocument;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;
import java.util.stream.Collectors;

import static dev.langchain4j.internal.Utils.isNullOrEmpty;
import static dev.langchain4j.internal.ValidationUtils.ensureTrue;

/**
 * Represents an Apache Solr core as an embedding store.
 * <p>
 * This implementation uses Solr’s dense vector field for k-NN search.
 * Ensure that your Solr schema defines a field (e.g., "vector") of a type that supports
 * vector search (such as "knn_vector").
 */
public class SolrEmbeddingStore implements EmbeddingStore<TextSegment> {

    private final String coreName;
    private final SolrClient solrClient;

    /**
     * Creates an instance of SolrEmbeddingStore for a given Solr server URL and core name.
     *
     * @param serverUrl the Solr server URL (e.g., "http://localhost:8983/solr")
     * @param coreName  the name of the Solr core/collection
     */
    public SolrEmbeddingStore(String serverUrl, String coreName) {
        this.solrClient = new HttpSolrClient.Builder(serverUrl).build();
        this.coreName = coreName;
    }

    /**
     * Creates an instance of SolrEmbeddingStore using a provided SolrClient.
     *
     * @param solrClient the SolrClient instance
     * @param coreName   the name of the Solr core/collection
     */
    public SolrEmbeddingStore(SolrClient solrClient, String coreName) {
        this.solrClient = solrClient;
        this.coreName = coreName;
    }

    public static Builder builder() {
        return new Builder();
    }

    public static class Builder {
        private String serverUrl;
        private String coreName;

        public Builder serverUrl(String serverUrl) {
            this.serverUrl = serverUrl;
            return this;
        }

        public Builder coreName(String coreName) {
            this.coreName = coreName;
            return this;
        }

        public SolrEmbeddingStore build() {
            return new SolrEmbeddingStore(serverUrl, coreName);
        }
    }

    @Override
    public String add(Embedding embedding) {
        String id = randomUUID();
        add(id, embedding);
        return id;
    }

    @Override
    public void add(String id, Embedding embedding) {
        addInternal(id, embedding, null);
    }

    @Override
    public String add(Embedding embedding, TextSegment textSegment) {
        String id = randomUUID();
        addInternal(id, embedding, textSegment);
        return id;
    }

    @Override
    public List<String> addAll(List<Embedding> embeddings) {
        List<String> ids = embeddings.stream()
                .map(ignored -> randomUUID())
                .collect(Collectors.toList());
        addAll(ids, embeddings, null);
        return ids;
    }

    @Override
    public void addAll(List<String> ids, List<Embedding> embeddings, List<TextSegment> segments) {
        if (isNullOrEmpty(ids) || isNullOrEmpty(embeddings)) {
            return;
        }
        ensureTrue(ids.size() == embeddings.size(), "ids size is not equal to embeddings size");
        if (segments != null) {
            ensureTrue(embeddings.size() == segments.size(), "embeddings size is not equal to segments size");
        }

        try {
            for (int i = 0; i < ids.size(); i++) {
                SolrInputDocument doc = new SolrInputDocument();
                doc.addField("id", ids.get(i));
                // Add the vector field. Here we convert the float[] to a List<Float>.
                doc.addField("vector", embeddingToSolrValue(embeddings.get(i)));
                // Optionally add text and metadata fields.
                if (segments != null) {
                    TextSegment segment = segments.get(i);
                    doc.addField("text", segment.getText());
                    Metadata metadata = segment.getMetadata();
                    if (metadata != null) {
                        doc.addField("metadata", metadata.asMap());
                    }
                }
                solrClient.add(coreName, doc);
            }
            solrClient.commit(coreName);
        } catch (Exception ex) {
            throw new RuntimeException("Solr request failed: " + ex.getMessage(), ex);
        }
    }

    @Override
    public EmbeddingSearchResult<TextSegment> search(EmbeddingSearchRequest request) {
        float[] queryVector = request.queryEmbedding().vector();
        // Build a Solr k-NN query. This example assumes your Solr schema supports knn_vector queries.
        // The syntax below uses Solr's query parser for k-NN search.
        String knnQuery = String.format("{!knn f=vector topK=%d}%s", request.maxResults(), vectorToString(queryVector));
        SolrQuery query = new SolrQuery();
        query.set("q", knnQuery);
        // Optionally, you can add filter queries or set minimum score if your schema supports it.
        try {
            QueryResponse response = solrClient.query(coreName, query);
            SolrDocumentList docs = response.getResults();
            List<EmbeddingMatch<TextSegment>> matches = docs.stream()
                    .map(doc -> {
                        float score = doc.getFieldValue("score") != null
                                ? ((Number) doc.getFieldValue("score")).floatValue()
                                : 0f;
                        String id = (String) doc.getFieldValue("id");
                        // Reconstruct embedding from the stored vector field.
                        float[] vector = solrValueToVector(doc.getFieldValue("vector"));
                        Embedding embedding = new Embedding(vector);
                        String text = (String) doc.getFieldValue("text");
                        Metadata metadata = null;
                        if (doc.getFieldValue("metadata") != null) {
                            metadata = Metadata.fromMap((java.util.Map<String, Object>) doc.getFieldValue("metadata"));
                        }
                        TextSegment segment = text == null ? null : TextSegment.from(text, metadata);
                        return new EmbeddingMatch<>(score, id, embedding, segment);
                    })
                    .collect(Collectors.toList());
            return new EmbeddingSearchResult<>(matches);
        } catch (Exception ex) {
            throw new RuntimeException("Solr search failed: " + ex.getMessage(), ex);
        }
    }

    private void addInternal(String id, Embedding embedding, TextSegment segment) {
        addAll(java.util.Collections.singletonList(id),
                java.util.Collections.singletonList(embedding),
                segment == null ? null : java.util.Collections.singletonList(segment));
    }

    private String randomUUID() {
        return UUID.randomUUID().toString();
    }

    /**
     * Converts a float[] embedding to a List<Float> for Solr.
     */
    private Object embeddingToSolrValue(Embedding embedding) {
        float[] vector = embedding.vector();
        List<Float> list = new ArrayList<>(vector.length);
        for (float f : vector) {
            list.add(f);
        }
        return list;
    }

    /**
     * Converts a float[] to a comma-separated string.
     */
    private String vectorToString(float[] vector) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < vector.length; i++) {
            sb.append(vector[i]);
            if (i < vector.length - 1) {
                sb.append(",");
            }
        }
        return sb.toString();
    }

    /**
     * Converts a Solr field value back to a float[].
     * Assumes the field is stored as a List or a comma-separated string.
     */
    private float[] solrValueToVector(Object value) {
        if (value instanceof List) {
            List<?> list = (List<?>) value;
            float[] vector = new float[list.size()];
            for (int i = 0; i < list.size(); i++) {
                vector[i] = ((Number) list.get(i)).floatValue();
            }
            return vector;
        } else if (value instanceof String) {
            String s = ((String) value).replaceAll("[\\[\\]]", "");
            String[] parts = s.split(",");
            float[] vector = new float[parts.length];
            for (int i = 0; i < parts.length; i++) {
                vector[i] = Float.parseFloat(parts[i].trim());
            }
            return vector;
        }
        throw new RuntimeException("Unsupported vector field type: " + value);
    }
}
```

---

### Explanation

1. **Client Setup and Constructors:**  
   The builder-style constructors let you create an instance by specifying the Solr server URL and core name. (You might later extend this with authentication or other Solr client settings.)

2. **Adding Documents:**  
   The `add`/`addAll` methods create a `SolrInputDocument` for each embedding. The vector is stored as a list of floats, and if available, text and metadata are also indexed.

3. **Searching:**  
   The `search` method builds a k‑NN query using Solr’s query parser syntax (adjust according to your Solr version/schema) and then maps each resulting document to an `EmbeddingMatch`.

4. **Utility Methods:**  
   Helper methods perform tasks like converting float arrays to strings (for query purposes) and converting stored values back to float arrays.

This should serve as a starting point for your LangChain4j Solr plugin. You can refine the mapping, error handling, and query construction as needed for your specific Solr configuration and use case.
