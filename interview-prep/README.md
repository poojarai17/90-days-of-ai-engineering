# Interview preparation

Use 30–45 minutes of the existing four-hour study block for independent practice. Attempt before using AI. Weekly mocks replace part of review day.

## Week 1: Python fundamentals
Explain identity vs equality; predict aliasing and shallow/deep copy; compare list, tuple, set and dict; explain mutable defaults.

Exercise: Implement frequency counting, deduplication preserving order, two-sum and CSV validation. Explain complexity.

## Week 2: Intermediate Python and APIs
Explain inheritance vs composition, ABCs, polymorphism, dataclasses, type hints, decorators, closures, args/kwargs, iterators and generators.

Exercise: Build a typed model-client interface with mock implementation, generator for records, Pydantic validation and pytest tests. Keep the LLM summarizer demo.

## Week 3: Data and ML
Explain broadcasting, vectorization, missing data, leakage, precision and recall.

Exercise: Implement cosine similarity, clean a dataframe, train a classifier with scikit-learn and compare metrics.

## Week 4: LLMs and embeddings
Explain tokenization, attention, context limits, embedding similarity and top-k complexity.

Exercise: Implement top-k retrieval using heapq; compare brute force and indexed retrieval.

## Week 5: RAG
Explain chunk overlap, recall@k, reranking and retrieval failure.

Exercise: Implement chunk iterator and test retrieval on a labeled corpus.

## Week 6: Training and inference
Explain tensors, gradients, batching, GIL, CPU vs GPU and multiprocessing tradeoffs.

Exercise: Compare sequential and process-pool CPU preprocessing; train a tiny PyTorch model.

## Week 7: Agents and concurrency
Explain coroutine vs thread vs process, event loop, cancellation, semaphore and timeout.

Exercise: Use asyncio.gather with bounded concurrency, timeout and mocked tool calls; test partial failure.

## Week 8: MCP and orchestration
Explain context managers, protocols, tool schema validation and shared state races.

Exercise: Implement a local tool server and test parallel calls and permission denial.

## Week 9: Production testing
Explain fixtures, mocks, patch location, structured logging, retries and idempotency.

Exercise: Write pytest parameterized tests, mock provider errors and record latency without logging secrets.

## Week 10: Deployment
Explain dependency pinning, virtual environments, packaging, health checks and graceful shutdown.

Exercise: Create pyproject.toml, reproducible environment and CI tests; demonstrate rollback.

## Week 11: Enterprise architecture
Explain dependency injection, interface segregation, transaction boundaries and tenant isolation.

Exercise: Implement tenant-scoped repository and test unauthorized access.

## Week 12: Product engineering
Explain evidence-based readiness, evaluation thresholds and technical tradeoffs.

Exercise: Conduct a timed architecture review, write acceptance criteria and demonstrate a verified fix.

## DSA practice track
Weeks 1–2: arrays, strings, hash maps, stacks and queues. Weeks 3–4: binary search, sorting, heaps, two pointers and sliding windows. Weeks 5–8: trees, BFS/DFS, graphs, topological sort and basic dynamic programming. Weeks 9–12: timed mixed problems and AI system design. Solve two problems per week without assistance; document time and space complexity.

This is preparation, not a guarantee of interview success.
