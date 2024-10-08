# Once upon a vector
So I've been indexing all of wikipedia as means to learn more about how to make search a better product overall.

During this research, I've discovered:

1. Most vector stores, although ahead of the keyword matching race, are not that good at combining fields
2. You quickly get the same challenges as you would keyword search, but you're dealing with vectors instead of keyword matching.
3. OpenSearch and Solr are both "weak" for this - but great for an initial search step to combine queries and return a single result through other tools in the backend.

# The problem with combining fields
## The problem
### Additive or product scoring can be noisy
Each field is, by definition, it's own entity.  When searching a document store, it eventually needs to join into a single score.  Using a greedy or nieve approach can help for the first few results, but given a large corpus it can quickly lead to noisy results.

# Assumptions
There are many assumptions people can make about a search engine.  Here are some:

* __Users are inheritly lazy.__  
  * __Don't expect direct input__. A user will only want to type or speak a simple phrase to find the document they want
  * __"Advanced search" interfaces are essentially a waste of time.__  Power users are rare and hard to come by.  And although they are among your favorite customers, if they are a power user they will likely want to implement your solution by oneself.  In other words, don't cater to the "advanced search" - no one will use it.
* __Expect that most queries are 1-4 words long.__  Although semantic searches drastically help with longer context queries, you won't get that out of a user.  So, search query terms are small.  No user will enter in his/her information to the level you would like without asking for frustration from the user.  
* __Users will login__.  Thanks to the popularity of MFA authentication, a user feels more secure through a login process.  This allows for user history, preferences, and click-actions to be recorded - giving a wealth of data that will help find what the user is looking for.
* __Users don't like you using your data__.  Perhaps it's the realization that most people like similar taste, allowing for recommendations to get easier to calculate with a few starting datapoints, but from a moral standpoint it is important that the user can find out what metadata was used in a search.  Also, it's probably the law.  And if it's not the law, it might be soon.

# What approaches can be done?
Below we explore some approaches to search that we can do.  With the knowledge and assumptions above, we can heavily improve search to evolve to a modern level and go beyond the simple chunk-and-dump methods pushed by 3rd party out-of-the-box solutions.

# The lay of the land

With solr as a search engine, we have a lot of tools that can help us achieve the above.  This search-api intends to achieve the above and be implemented in a multi-phase approach:

## Phases of development
### Phase 1: get-er-done.  

Goal: support indexing for 3 types of vectors and make a basic search api that can handle search strategies for all these index types.  Allow for the same fields to have BM25 rankings via keyword searches as well.

This will allow for indices that are traditionally keyword indices to transition into a more vector-based format.  

### Phase 2: normalization
BM25 has a wide range of scoring.  Cosine similarity is -1 to 1 but often 0 to 1.  Adding these through bq queries, although helpful, is not the best way to approach search.

Instead, each of these scales need to be normalized and weighted.

### Phase 3: n-gram attack

The next step is to index multiple fields on a single vector field.  This involves 1-gram, 2-gram, and up to around 4-5 grams.  NLP would be used to identify which n-grams should be used to calculate the embedding.

### Phase 4: memorization

Integrate user analytics and user metadata to help better calculate vectors for the user query.

### Phase 5: ?? 

We're just planning up to phase 4 for now.

## Three ways to index vectors in OpenSearch or Solr.

This will allow for three types of vector storage for a single document:
1. Inline vectors - the embedding is stored in the same document.  This is typical of a title field.
2. Embedded documents - when a document has a large field, it would need to be separated into chunks and added as a child document field in the same corpus.
3. Externalized embeddings - for multi-valued fields that bring on a 1-to-many relationship with the document but not necessarily updated in the same manner (such as user names or user comments), being able to join with these documents is key.

* Be able to combine multiple search strategies in a sensible way.  Solr's OOTB ranking system will either need custom ranking systems or have calcuations done using multiple microservices to get a single answer.

# General Discussion

I've been working on several vector-based ranking points, especially regarding the challenges of combining BM25 and similarity scores, as well as using vector-based n-gram approaches to improve search quality. Let's unpack these concepts:

### Challenges with Combining BM25 and Vector Similarity Scores
1. **Different Scales of Scores**:
   - **BM25 scores** can vary widely, depending on the query term frequency, document length, and other factors. They can often be unpredictable, sometimes leading to extremely high scores.
   - **Vector similarity scores**, especially cosine similarity, are usually constrained between -1 and 1, with positive values indicating similarity. This difference in scale makes directly combining them challenging without some normalization.
  
   If one adds or multiplies these scores without normalization, **BM25 scores** often dominate the final ranking, which may lead to unintended boosts for documents that aren't necessarily the most semantically relevant. Alternatively, if one multiplies, small vector scores can end up with disproportionately small or large combined values, which can hurt relevance.

   **Normalization** is the key here. One could normalize BM25 scores and vector scores onto a common scale, perhaps between 0 and 1, and then combine them. This allows both to contribute meaningfully without overwhelming the final score. This could be a promising approach for a more balanced ranking system.

2. **Additive vs. Multiplicative Combination**:
   - Using the **additive approach** is easier to implement within Solr and is effective in many cases. However, it tends to favor documents that satisfy any criterion even if they are not particularly strong on individual vectors.
   - The **multiplicative approach** can sometimes make more intuitive sense for semantic matches. When both BM25 and semantic scores are high, the product of the scores is also high, emphasizing documents that match well across multiple facets.
   - But this can lead to documents getting "undeserved boosts." This is why tuning and balancing are critical in practical applications.

### Multi-Vector Analysis Using N-Grams
One approach could be the potential for using **multiple vectors** for different n-grams within a document. This idea addresses some important aspects of improving search quality:
1. **N-gram-based Vector Analysis**:
   - By creating vectors for **n-grams** (e.g., 2-token, 3-token sequences), one captures phrases or entities that are contextually significant—like “New Jersey Devils.” This helps differentiate between cases where those words separately appear in documents versus when they are used as a unified concept.
   - These vectors could be treated as separate fields (e.g., `bigram-vector`, `trigram-vector`, etc.), allowing one to compute similarity based on different semantic resolutions.

2. **Handling in Solr**:
   - Solr isn’t inherently optimized for complex cross-field vector analysis within a single search. If one wants to combine vectors across **multiple semantic features** (like unigram, bigram, and trigram vectors), doing so in a single Solr query might lead to suboptimal scoring.
   - Instead, using Solr to handle the initial document retrieval and then **refining the ranking externally**—makes a lot of sense. By treating Solr as a “good document store” for initial candidates, one can then perform further sophisticated scoring or normalizations outside Solr. This gives one full control over how different vectors, n-grams, or semantic features influence the final ranking.

### Combining Multiple Searches Programmatically
- To do this effectively, one can **run multiple queries**, each tuned for different n-gram features or specific semantic aspects.
- Once one has results from these different queries, one could:
  - **Normalize the scores** for each result set to bring them onto the same scale.
  - **Aggregate the results** using strategies like averaging, weighted combinations, or custom functions to emphasize certain aspects over others.
- This approach essentially **decouples retrieval and ranking**: Solr does the initial retrieval based on a combination of n-gram and vector features, while more nuanced scoring is handled afterward.

### Practical Workflow for Multi-Vector Analysis
1. **Initial Retrieval in Solr**:
   - Store **multiple vector representations** (e.g., `body-vector`, `title-vector`, `bigram-vector`, `trigram-vector`, etc.) in Solr.
   - Use Solr’s search capabilities to retrieve a candidate set of documents based on a mix of **BM25 scores**, **semantic vectors**, and **boosted fields**.

2. **Score Normalization and Fusion**:
   - Once the API has the initial results, **normalize scores** to ensure fair combination across multiple features.
   - Combine these scores, perhaps using a weighted **linear combination** (e.g., α * BM25 + β * body-vector + γ * bigram-vector), or even more sophisticated **machine learning models** to rank the candidates.

3. **Post-Processing for Final Ranking**:
   - Re-rank the candidate documents based on the fused scores.
   - Consider using **neural re-ranking models** if available, as they can further refine the ranking using deep features.

### Conclusion
The Search API has been approaching this in a strategic way:
- **Single-Query Approach**: Starting with single-query combinations (using additive scores) gives one a baseline to work from, while avoiding the complexity of multiple retrievals and combinations.
- **AB Testing and Scaling Complexity**: Once the search API have a baseline from Solr, A/B testing additive versus multiplicative score aggregation will help one understand what works best in practice. From there, the API can scale up to multiple queries and external scoring.
- **N-Gram and Multi-Vector Focus**: The idea of breaking down the document into n-grams and treating them as separate entities is powerful, especially for more conversational or entity-heavy searches. For now, a simplified version within Solr is practical, but scaling it to multiple levels of analysis externally will offer much more control.

For now, focusing on tuning our **single-query approach** (e.g., using boost, fq, additive scoring) is a great start. Over time, incorporating **external fusion of scores** or **product-based ranking** will allow for a more sophisticated, entity-aware search engine—something particularly important for search phrases with very specific meanings, like “New Jersey Devils.”