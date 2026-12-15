# Week 5: RAG and vector databases

Resource: https://qdrant.tech/documentation/

## Day 29: Document ingestion

### Topic-specific learning resources
- [PDF parsing](https://pypdf.readthedocs.io/en/stable/user/extract-text.html)
- [Metadata and payload](https://qdrant.tech/documentation/concepts/payload/)
- [Idempotency](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)

### Senior interview-derived learning objectives
- [ ] Parsing PDFs, metadata, ingestion idempotency
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating document ingestion; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-29: document ingestion`

## Day 30: Chunking

### Topic-specific learning resources
- [Fixed and semantic chunking](https://docs.langchain.com/oss/python/integrations/splitters)
- [Recursive splitting and overlap](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter)

### Senior interview-derived learning objectives
- [ ] Fixed/semantic chunking, overlap, document boundaries
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating chunking; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-30: chunking`

## Day 31: Vector indexes

### Topic-specific learning resources
- [ANN and HNSW](https://qdrant.tech/documentation/concepts/indexing/)
- [Filtering](https://qdrant.tech/documentation/concepts/filtering/)
- [Recall and latency](https://github.com/erikbern/ann-benchmarks)

### Senior interview-derived learning objectives
- [ ] ANN, HNSW, recall/latency tradeoffs, vector filtering
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating vector indexes; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-31: vector indexes`

## Day 32: Hybrid retrieval

### Topic-specific learning resources
- [BM25](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html)
- [Hybrid and RRF](https://qdrant.tech/documentation/concepts/hybrid-queries/)

### Senior interview-derived learning objectives
- [ ] BM25, hybrid retrieval, reciprocal rank fusion
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating hybrid retrieval; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-32: hybrid retrieval`

## Day 33: Reranking

### Topic-specific learning resources
- [Cross-encoder reranking](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)
- [Context and citations](https://platform.openai.com/docs/guides/tools-file-search)

### Senior interview-derived learning objectives
- [ ] Cross-encoder reranking, citations, context budgeting
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating reranking; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-33: reranking`

## Day 34: Build cited RAG assistant

### Topic-specific learning resources
- [RAG pipeline](https://docs.langchain.com/oss/python/langchain/retrieval)
- [Access filtering](https://qdrant.tech/documentation/concepts/filtering/)
- [Recall@k and MRR](https://www.sbert.net/docs/package_reference/sentence_transformer/evaluation.html)

### Senior interview-derived learning objectives
- [ ] RAG pipeline, access filtering, retrieval recall@k and MRR
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build cited rag assistant; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-34: build cited rag assistant`

## Day 35: Measure retrieval quality

### Topic-specific learning resources
- [Retrieval evaluation](https://docs.ragas.io/en/stable/)
- [Private-document filtering](https://qdrant.tech/documentation/concepts/filtering/)
- [Chunk iterator](https://docs.python.org/3/tutorial/classes.html#generators)

### Senior interview-derived learning objectives
- [ ] Mock: design private-document RAG and diagnose bad retrieval
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-35: measure retrieval quality`

## Interview preparation: RAG

- [ ] Oral questions: Explain chunk overlap, recall@k, reranking and retrieval failure.
- [ ] Coding exercise: Implement chunk iterator and test retrieval on a labeled corpus.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://qdrant.tech/documentation/
