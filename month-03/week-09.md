# Week 9: Evaluation and observability

Resource: https://cookbook.openai.com/

## Day 57: Evaluation datasets

### Topic-specific learning resources
- [Golden datasets and offline evaluation](https://platform.openai.com/docs/guides/evaluation-best-practices)
- [Data splits](https://scikit-learn.org/stable/modules/cross_validation.html)
- [Online experiments](https://sre.google/workbook/canarying-releases/)

### Senior interview-derived learning objectives
- [ ] Golden datasets, splits, offline vs online evaluation
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating evaluation datasets; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-57: evaluation datasets`

## Day 58: Accuracy and hallucinations

### Topic-specific learning resources
- [Groundedness and hallucinations](https://docs.ragas.io/en/stable/)
- [Precision and recall](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Judge calibration](https://platform.openai.com/docs/guides/evaluation-best-practices)

### Senior interview-derived learning objectives
- [ ] Groundedness, hallucination, precision/recall, judge calibration
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating accuracy and hallucinations; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-58: accuracy and hallucinations`

## Day 59: Prompt injection defenses

### Topic-specific learning resources
- [Prompt injection and adversarial tests](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [PII redaction](https://microsoft.github.io/presidio/)

### Senior interview-derived learning objectives
- [ ] Prompt injection, adversarial tests, PII redaction
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating prompt injection defenses; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-59: prompt injection defenses`

## Day 60: Tracing and latency

### Topic-specific learning resources
- [Tracing](https://opentelemetry.io/docs/concepts/signals/traces/)
- [Latency percentiles](https://prometheus.io/docs/practices/histograms/)
- [Profiling](https://docs.python.org/3/library/profile.html)
- [Structured logs](https://opentelemetry.io/docs/concepts/signals/logs/)

### Senior interview-derived learning objectives
- [ ] Tracing, p95/p99, profiling, structured logs
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating tracing and latency; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-60: tracing and latency`

## Day 61: Cost budgets

### Topic-specific learning resources
- [Token budgets](https://platform.openai.com/docs/guides/text)
- [Prompt caching](https://platform.openai.com/docs/guides/prompt-caching)
- [Cost quality evaluation](https://platform.openai.com/docs/guides/evaluation-best-practices)

### Senior interview-derived learning objectives
- [ ] Token budgets, caching, cost/quality tradeoffs
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating cost budgets; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-61: cost budgets`

## Day 62: Automated regression tests

### Topic-specific learning resources
- [Fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html)
- [Mocking and patch](https://docs.python.org/3/library/unittest.mock.html)
- [Regression gates](https://docs.github.com/en/actions)
- [Flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html)

### Senior interview-derived learning objectives
- [ ] pytest fixtures, mocking, regression gates, flaky tests
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating automated regression tests; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-62: automated regression tests`

## Day 63: Publish evaluation report

### Topic-specific learning resources
- [Evaluation report](https://platform.openai.com/docs/guides/evaluation-best-practices)
- [Parameterized tests](https://docs.pytest.org/en/stable/how-to/parametrize.html)
- [Logging hygiene](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

### Senior interview-derived learning objectives
- [ ] Mock: investigate declining answer quality
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-63: publish evaluation report`

## Interview preparation: Production testing

- [ ] Oral questions: Explain fixtures, mocks, patch location, structured logging, retries and idempotency.
- [ ] Coding exercise: Write pytest parameterized tests, mock provider errors and record latency without logging secrets.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://docs.pytest.org/en/stable/
