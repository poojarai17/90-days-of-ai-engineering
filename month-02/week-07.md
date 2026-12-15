# Week 7: Agents and tool calling

Resource: https://huggingface.co/learn/agents-course

## Day 43: Structured tool schemas

### Topic-specific learning resources
- [Tool calling and schemas](https://platform.openai.com/docs/guides/function-calling)
- [Validation](https://docs.pydantic.dev/latest/concepts/models/)
- [Provider protocols](https://docs.python.org/3/library/typing.html#typing.Protocol)

### Senior interview-derived learning objectives
- [ ] Tool schemas, validation, provider abstraction
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating structured tool schemas; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-43: structured tool schemas`

## Day 44: Agent loops and state

### Topic-specific learning resources
- [Agent loops and state](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Workflow versus agent](https://docs.langchain.com/oss/python/langgraph/workflows-agents)

### Senior interview-derived learning objectives
- [ ] Agent state, deterministic workflows, loop limits
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating agent loops and state; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-44: agent loops and state`

## Day 45: Memory and reasoning

### Topic-specific learning resources
- [Memory and context](https://docs.langchain.com/oss/python/langgraph/add-memory)
- [Reasoning evaluation](https://platform.openai.com/docs/guides/evaluation-best-practices)

### Senior interview-derived learning objectives
- [ ] Memory, context compaction, reasoning evaluation
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating memory and reasoning; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-45: memory and reasoning`

## Day 46: Retries and timeouts

### Topic-specific learning resources
- [GIL and threads](https://docs.python.org/3/library/threading.html)
- [Processes](https://docs.python.org/3/library/multiprocessing.html)
- [Async tasks and cancellation](https://docs.python.org/3/library/asyncio-task.html)
- [Semaphores](https://docs.python.org/3/library/asyncio-sync.html)
- [Rate limits](https://platform.openai.com/docs/guides/rate-limits)

### Senior interview-derived learning objectives
- [ ] GIL in standard CPython, threads vs processes, asyncio, cancellation, semaphores, rate limits
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating retries and timeouts; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-46: retries and timeouts`

## Day 47: Human approval

### Topic-specific learning resources
- [Human approval](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [Least privilege](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Idempotency](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)

### Senior interview-derived learning objectives
- [ ] Human approval, least privilege, idempotency
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating human approval; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-47: human approval`

## Day 48: Build tool-using assistant

### Topic-specific learning resources
- [Concurrent calls and partial failures](https://docs.python.org/3/library/asyncio-task.html)
- [Backoff and jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Tool assistant](https://platform.openai.com/docs/guides/function-calling)

### Senior interview-derived learning objectives
- [ ] Build concurrent tool calls, backoff with jitter, partial failure
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build tool-using assistant; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-48: build tool-using assistant`

## Day 49: Test failure modes

### Topic-specific learning resources
- [Bounded concurrency](https://docs.python.org/3/library/asyncio-sync.html)
- [Timeouts and gather](https://docs.python.org/3/library/asyncio-task.html)
- [Mock failures](https://docs.python.org/3/library/unittest.mock.html)

### Senior interview-derived learning objectives
- [ ] Mock: schedule 1000 LLM calls under rate limits
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-49: test failure modes`

## Interview preparation: Agents and concurrency

- [ ] Oral questions: Explain coroutine vs thread vs process, event loop, cancellation, semaphore and timeout.
- [ ] Coding exercise: Use asyncio.gather with bounded concurrency, timeout and mocked tool calls; test partial failure.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://docs.python.org/3/library/asyncio.html
