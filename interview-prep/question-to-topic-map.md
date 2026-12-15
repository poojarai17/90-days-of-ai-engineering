# Interview-derived curriculum map

Public candidate reports are anecdotal, not verified company question banks or frequency statistics. The daily objectives combine reported themes with representative engineering questions and the target role requirements.

Sources:
- https://leetcode.com/discuss/post/6879712/ — reported senior MLE interview: RAG chunking, encoder tradeoffs, embedding training and fine-tuning.
- https://www.screna.ai/experience/fa155794-f840-45d2-b3da-ebd795d59e2d — reported senior RAG architecture interview.
- https://interviewplan.ai/interview-questions/machine-learning-engineer — secondary preparation guide: serving, drift, deployment and ML design.

## Week 1
- Day 1: Reference counting, cyclic GC, tracemalloc; diagnose retained objects
- Day 2: Hash tables, collision handling, amortized complexity; implement LRU
- Day 3: String processing, stack/queue, sliding window
- Day 4: Nested copying, hash contracts, memory profiling
- Day 5: Closures, mutable defaults, argument binding
- Day 6: Streaming CSV with generators and bounded memory
- Day 7: Mock: explain memory leak and implement frequency counter

## Week 2
- Day 8: HTTP semantics, connection pooling, status codes
- Day 9: OOP, MRO, super, ABC, composition, protocols; provider interface
- Day 10: Decorators, functools.wraps, iterators, generators, context managers
- Day 11: Type hints, Pydantic schemas, structured output validation
- Day 12: FastAPI sync vs async, dependency injection, exception mapping
- Day 13: Mock LLM, pytest fixtures, retries and idempotency
- Day 14: Mock: design provider abstraction and debug API

## Week 3
- Day 15: Linear algebra, dot products, norms, cosine similarity
- Day 16: Probability, Bayes, distributions, bias variance
- Day 17: NumPy broadcasting, strides, views vs copies, vectorization
- Day 18: Pandas joins, groupby, chunked reads, missing values, leakage
- Day 19: Linear/logistic regression, gradient descent, regularization; implement NumPy regression
- Day 20: Trees, ensembles, imbalance, precision recall ROC, cross-validation
- Day 21: Mock: process dataset exceeding RAM and explain metric choice

## Week 4
- Day 22: BPE, tokenization, vocabulary, special tokens
- Day 23: Embedding training, cosine vs dot product, contrastive loss
- Day 24: Self-attention, QKV, masking, positional encodings, BERT MLM/NSP
- Day 25: Transformer blocks, KV cache, context limits, decoding temperature/top-p
- Day 26: Bi-encoder vs cross-encoder, top-k heap, SQL indexes, UI
- Day 27: Semantic search, batching, latency benchmark
- Day 28: Mock: explain transformer and implement top-k

## Week 5
- Day 29: Parsing PDFs, metadata, ingestion idempotency
- Day 30: Fixed/semantic chunking, overlap, document boundaries
- Day 31: ANN, HNSW, recall/latency tradeoffs, vector filtering
- Day 32: BM25, hybrid retrieval, reciprocal rank fusion
- Day 33: Cross-encoder reranking, citations, context budgeting
- Day 34: RAG pipeline, access filtering, retrieval recall@k and MRR
- Day 35: Mock: design private-document RAG and diagnose bad retrieval

## Week 6
- Day 36: PyTorch tensors, autograd, detach, no_grad
- Day 37: Loss, optimizer, backprop, gradient accumulation
- Day 38: GPU memory, mixed precision, profiling, OOM
- Day 39: Batching, quantization, KV cache, throughput vs latency
- Day 40: PEFT, LoRA, instruction tuning, data quality
- Day 41: Compare base and adapted model, reproducibility, checkpointing
- Day 42: Mock: debug training divergence and GPU OOM

## Week 7
- Day 43: Tool schemas, validation, provider abstraction
- Day 44: Agent state, deterministic workflows, loop limits
- Day 45: Memory, context compaction, reasoning evaluation
- Day 46: GIL in standard CPython, threads vs processes, asyncio, cancellation, semaphores, rate limits
- Day 47: Human approval, least privilege, idempotency
- Day 48: Build concurrent tool calls, backoff with jitter, partial failure
- Day 49: Mock: schedule 1000 LLM calls under rate limits

## Week 8
- Day 50: MCP host/client/server, transports, capabilities
- Day 51: Tools/resources/prompts, schema contracts, local server
- Day 52: Authentication, permissions, untrusted tool outputs
- Day 53: LangGraph state, checkpointing, DAGs, topological sort
- Day 54: Parallel agents, queues, race conditions, deadlocks
- Day 55: Research workflow, bounded concurrency, trace and audit
- Day 56: Mock: design secure multi-agent workflow

## Week 9
- Day 57: Golden datasets, splits, offline vs online evaluation
- Day 58: Groundedness, hallucination, precision/recall, judge calibration
- Day 59: Prompt injection, adversarial tests, PII redaction
- Day 60: Tracing, p95/p99, profiling, structured logs
- Day 61: Token budgets, caching, cost/quality tradeoffs
- Day 62: pytest fixtures, mocking, regression gates, flaky tests
- Day 63: Mock: investigate declining answer quality

## Week 10
- Day 64: Docker layers, multi-stage build, dependency pinning
- Day 65: Compose, health checks, secrets, graceful shutdown
- Day 66: Kubernetes pods, services, autoscaling, probes
- Day 67: GPU scheduling, data/model parallelism, serving queues
- Day 68: CI/CD, model registry, canary and shadow rollout
- Day 69: Drift, SLOs, rollback, alerting
- Day 70: Mock: design low-latency model serving

## Week 11
- Day 71: API contracts, microservices, SQL transactions
- Day 72: Tenant isolation, row-level security, authorization tests
- Day 73: OAuth2, OIDC, JWT validation, token expiry
- Day 74: SSO, SAML, identity federation
- Day 75: Governance, audit, retention, threat modeling
- Day 76: Integration tests, load tests, failure injection
- Day 77: Mock: secure multi-tenant AI platform

## Week 12
- Day 78: Product inventory, repository inspection, evidence
- Day 79: Architecture maps, dependency graphs, integration matrix
- Day 80: Competitive benchmarking, scoring rubric, evidence quality
- Day 81: Customer journeys, acceptance criteria, backlog prioritization
- Day 82: Readiness dashboard, SLOs, risk and cost
- Day 83: Packaging, demo, deployment validation
- Day 84: Mock: five-day product assessment and project deep dive

The Python internals and production scenarios are representative practice, not attributed to specific employers. Use the existing study budget; advanced objectives are stretch topics if foundational work is incomplete.
