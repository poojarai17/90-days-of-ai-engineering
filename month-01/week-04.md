# Week 4: LLMs and embeddings

Resource: https://huggingface.co/learn/llm-course

## Day 22: Tokenization

### Topic-specific learning resources
- [Tokenization, BPE, vocabulary](https://huggingface.co/learn/llm-course/chapter6/5)
- [Special tokens](https://huggingface.co/docs/transformers/main_classes/tokenizer)

### Senior interview-derived learning objectives
- [ ] BPE, tokenization, vocabulary, special tokens
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating tokenization; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-22: tokenization`

## Day 23: Embeddings and similarity

### Topic-specific learning resources
- [Embeddings and similarity](https://www.sbert.net/docs/sentence_transformer/usage/semantic_textual_similarity.html)
- [Contrastive training](https://www.sbert.net/docs/sentence_transformer/loss_overview.html)

### Senior interview-derived learning objectives
- [ ] Embedding training, cosine vs dot product, contrastive loss
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating embeddings and similarity; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-23: embeddings and similarity`

## Day 24: Attention and transformers

### Topic-specific learning resources
- [Transformer and QKV](https://jalammar.github.io/illustrated-transformer/)
- [Attention and masking](https://arxiv.org/abs/1706.03762)
- [BERT MLM and NSP](https://arxiv.org/abs/1810.04805)

### Senior interview-derived learning objectives
- [ ] Self-attention, QKV, masking, positional encodings, BERT MLM/NSP
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating attention and transformers; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-24: attention and transformers`

## Day 25: Context windows and cost

### Topic-specific learning resources
- [KV cache](https://huggingface.co/docs/transformers/kv_cache)
- [Decoding temperature and top-p](https://huggingface.co/docs/transformers/generation_strategies)
- [Context and token costs](https://platform.openai.com/docs/guides/text)

### Senior interview-derived learning objectives
- [ ] Transformer blocks, KV cache, context limits, decoding temperature/top-p
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating context windows and cost; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-25: context windows and cost`

## Day 26: SQL and simple JavaScript UI

### Topic-specific learning resources
- [Bi-encoder and cross-encoder](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)
- [Heap top-k](https://docs.python.org/3/library/heapq.html)
- [SQL indexes](https://www.postgresql.org/docs/current/indexes.html)
- [JavaScript UI](https://developer.mozilla.org/en-US/docs/Learn_web_development)

### Senior interview-derived learning objectives
- [ ] Bi-encoder vs cross-encoder, top-k heap, SQL indexes, UI
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating sql and simple javascript ui; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-26: sql and simple javascript ui`

## Day 27: Build semantic search application

### Topic-specific learning resources
- [Semantic search](https://www.sbert.net/examples/sentence_transformer/applications/semantic-search/README.html)
- [Batch encoding](https://www.sbert.net/docs/package_reference/sentence_transformer/SentenceTransformer.html)
- [Latency measurement](https://docs.python.org/3/library/time.html#time.perf_counter)

### Senior interview-derived learning objectives
- [ ] Semantic search, batching, latency benchmark
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build semantic search application; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-27: build semantic search application`

## Day 28: Evaluate and demo

### Topic-specific learning resources
- [Transformer review](https://huggingface.co/learn/llm-course/chapter1/4)
- [Top-k practice](https://docs.python.org/3/library/heapq.html)
- [Retrieval metrics](https://www.sbert.net/docs/package_reference/sentence_transformer/evaluation.html)

### Senior interview-derived learning objectives
- [ ] Mock: explain transformer and implement top-k
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-28: evaluate and demo`

## Interview preparation: LLMs and embeddings

- [ ] Oral questions: Explain tokenization, attention, context limits, embedding similarity and top-k complexity.
- [ ] Coding exercise: Implement top-k retrieval using heapq; compare brute force and indexed retrieval.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://huggingface.co/learn/llm-course
