# Week 2: APIs and first LLM application

Resource: https://fastapi.tiangolo.com/tutorial/

## Day 8: HTTP and JSON

### Topic-specific learning resources
- [HTTP semantics](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [Status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Connection pooling](https://requests.readthedocs.io/en/latest/user/advanced/)
- [JSON](https://docs.python.org/3/library/json.html)

### Senior interview-derived learning objectives
- [ ] HTTP semantics, connection pooling, status codes
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating http and json; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-8: http and json`

## Day 9: Python requests and environment secrets

### Topic-specific learning resources
- [Requests and sessions](https://requests.readthedocs.io/en/latest/user/quickstart/)
- [Environment secrets](https://docs.python.org/3/library/os.html#os.environ)
- [OOP, inheritance, composition](https://docs.python.org/3/tutorial/classes.html)
- [MRO and super](https://docs.python.org/3/library/functions.html#super)
- [ABCs](https://docs.python.org/3/library/abc.html)
- [Protocols](https://docs.python.org/3/library/typing.html#typing.Protocol)

### Senior interview-derived learning objectives
- [ ] OOP, MRO, super, ABC, composition, protocols
- [ ] provider interface
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating python requests and environment secrets; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-9: python requests and environment secrets`

## Day 10: LLM API and local mock

### Topic-specific learning resources
- [LLM API](https://platform.openai.com/docs/guides/text)
- [Mocking](https://docs.python.org/3/library/unittest.mock.html)
- [Decorators and wraps](https://docs.python.org/3/library/functools.html)
- [Iterators and generators](https://docs.python.org/3/tutorial/classes.html#iterators)
- [Context managers](https://docs.python.org/3/library/contextlib.html)

### Senior interview-derived learning objectives
- [ ] Decorators, functools.wraps, iterators, generators, context managers
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating llm api and local mock; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-10: llm api and local mock`

## Day 11: Prompting and structured outputs

### Topic-specific learning resources
- [Prompting](https://platform.openai.com/docs/guides/prompt-engineering)
- [Structured outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Pydantic validation](https://docs.pydantic.dev/latest/concepts/models/)
- [Type hints](https://docs.python.org/3/library/typing.html)

### Senior interview-derived learning objectives
- [ ] Type hints, Pydantic schemas, structured output validation
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating prompting and structured outputs; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-11: prompting and structured outputs`

## Day 12: FastAPI endpoint

### Topic-specific learning resources
- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Async versus sync](https://fastapi.tiangolo.com/async/)
- [Dependency injection](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [Exception mapping](https://fastapi.tiangolo.com/tutorial/handling-errors/)

### Senior interview-derived learning objectives
- [ ] FastAPI sync vs async, dependency injection, exception mapping
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating fastapi endpoint; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-12: fastapi endpoint`

## Day 13: Build a text summarizer with tests

### Topic-specific learning resources
- [Summarization examples](https://huggingface.co/docs/transformers/tasks/summarization)
- [Fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)
- [Mocking](https://docs.python.org/3/library/unittest.mock.html)
- [Retries](https://tenacity.readthedocs.io/en/latest/)
- [Idempotency](https://developer.mozilla.org/en-US/docs/Glossary/Idempotent)

### Senior interview-derived learning objectives
- [ ] Mock LLM, pytest fixtures, retries and idempotency
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build a text summarizer with tests; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-13: build a text summarizer with tests`

## Day 14: Demo and review

### Topic-specific learning resources
- [Provider interfaces and dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [Closures and arguments](https://docs.python.org/3/tutorial/controlflow.html)
- [API testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [OOP review video](https://cs50.harvard.edu/python/2022/weeks/8/)

### Senior interview-derived learning objectives
- [ ] Mock: design provider abstraction and debug API
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-14: demo and review`

## Interview preparation: Intermediate Python and APIs

- [ ] Oral questions: Explain inheritance vs composition, ABCs, polymorphism, dataclasses, type hints, decorators, closures, args/kwargs, iterators and generators.
- [ ] Coding exercise: Build a typed model-client interface with mock implementation, generator for records, Pydantic validation and pytest tests. Keep the LLM summarizer demo.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://docs.python.org/3/library/abc.html
