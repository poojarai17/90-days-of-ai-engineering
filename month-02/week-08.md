# Week 8: MCP and multi-agent workflows

Resource: https://modelcontextprotocol.io/

## Day 50: MCP architecture

### Topic-specific learning resources
- [MCP architecture and transports](https://modelcontextprotocol.io/docs/learn/architecture)
- [Capabilities and protocol](https://modelcontextprotocol.io/specification/)

### Senior interview-derived learning objectives
- [ ] MCP host/client/server, transports, capabilities
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating mcp architecture; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-50: mcp architecture`

## Day 51: Build local MCP server

### Topic-specific learning resources
- [MCP server tutorial](https://modelcontextprotocol.io/docs/develop/build-server)
- [Python SDK and tools/resources/prompts](https://github.com/modelcontextprotocol/python-sdk)
- [Schema contracts](https://json-schema.org/learn/getting-started-step-by-step)

### Senior interview-derived learning objectives
- [ ] Tools/resources/prompts, schema contracts, local server
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build local mcp server; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-51: build local mcp server`

## Day 52: Connect client and permissions

### Topic-specific learning resources
- [MCP client](https://modelcontextprotocol.io/docs/develop/build-client)
- [Authorization](https://modelcontextprotocol.io/specification/)
- [Untrusted outputs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

### Senior interview-derived learning objectives
- [ ] Authentication, permissions, untrusted tool outputs
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating connect client and permissions; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-52: connect client and permissions`

## Day 53: LangGraph state graph

### Topic-specific learning resources
- [State graphs](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Checkpointing](https://docs.langchain.com/oss/python/langgraph/persistence)
- [DAGs and topological sort](https://docs.python.org/3/library/graphlib.html)

### Senior interview-derived learning objectives
- [ ] LangGraph state, checkpointing, DAGs, topological sort
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating langgraph state graph; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-53: langgraph state graph`

## Day 54: Parallel agent tasks

### Topic-specific learning resources
- [Parallel workflows](https://docs.langchain.com/oss/python/langgraph/workflows-agents)
- [Async queues](https://docs.python.org/3/library/asyncio-queue.html)
- [Locks and races](https://docs.python.org/3/library/asyncio-sync.html)
- [Thread deadlocks](https://docs.python.org/3/library/concurrent.futures.html)

### Senior interview-derived learning objectives
- [ ] Parallel agents, queues, race conditions, deadlocks
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating parallel agent tasks; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-54: parallel agent tasks`

## Day 55: Build research automation

### Topic-specific learning resources
- [Research workflow](https://docs.langchain.com/oss/python/langgraph/workflows-agents)
- [Bounded concurrency](https://docs.python.org/3/library/asyncio-sync.html)
- [Tracing](https://langfuse.com/docs)

### Senior interview-derived learning objectives
- [ ] Research workflow, bounded concurrency, trace and audit
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Build a runnable example demonstrating build research automation; include normal and edge cases.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-55: build research automation`

## Day 56: Review security and reliability

### Topic-specific learning resources
- [MCP security](https://modelcontextprotocol.io/specification/)
- [Context managers](https://docs.python.org/3/library/contextlib.html)
- [Protocols](https://docs.python.org/3/library/typing.html)
- [Tool server tests](https://github.com/modelcontextprotocol/python-sdk)

### Senior interview-derived learning objectives
- [ ] Mock: design secure multi-agent workflow
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.

- [ ] Study the topic and write a short explanation.
- [ ] Review the week's work, run tests and record gaps.
- [ ] Explain one trade-off or limitation in your own words.
- Suggested commit: `day-56: review security and reliability`

## Interview preparation: MCP and orchestration

- [ ] Oral questions: Explain context managers, protocols, tool schema validation and shared state races.
- [ ] Coding exercise: Implement a local tool server and test parallel calls and permission denial.
- [ ] Weekly mock: 15 minutes oral questions, 30 minutes independent coding, 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20 before moving on.
- Reference: https://modelcontextprotocol.io/
