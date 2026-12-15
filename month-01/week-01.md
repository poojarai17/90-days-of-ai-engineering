# Week 1: Python fundamentals, Git and AI coding assistants

Study resource: https://cs50.harvard.edu/python/
Reference: https://docs.python.org/3/tutorial/
Copy semantics: https://docs.python.org/3/library/copy.html

Daily budget: 90 min concepts, 90 min hands-on, 45 min interview practice, 15 min notes and commit. Treat the topics as first-pass coverage, revisit difficult concepts in later weeks.

## Day 1: Setup, syntax and Git

### Senior interview-derived learning objectives
- [ ] Reference counting, cyclic GC, tracemalloc
- [ ] diagnose retained objects
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] Interpreter vs script
- [ ] REPL
- [ ] indentation
- [ ] comments
- [ ] identifiers
- [ ] keywords
- [ ] print/input
- [ ] imports
- [ ] venv
- [ ] pip
- [ ] git status/add/commit
- [ ] .gitignore

### Practical exercise
- [ ] Create a profile CLI; run from terminal and commit.

### Interview questions
- [ ] Why does indentation matter? What is a virtual environment?
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-1: setup, syntax and git`

## Day 2: Types, objects and memory

### Senior interview-derived learning objectives
- [ ] Hash tables, collision handling, amortized complexity
- [ ] implement LRU
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] int
- [ ] float
- [ ] bool
- [ ] str
- [ ] None
- [ ] dynamic typing
- [ ] type conversion
- [ ] truthiness
- [ ] arithmetic/comparison/logical operators
- [ ] identity vs equality
- [ ] references
- [ ] mutable vs immutable objects
- [ ] hashability
- [ ] floating point
- [ ] f-strings

### Practical exercise
- [ ] Build token cost calculator with hypothetical rates; compare is and == and demonstrate aliasing.

### Interview questions
- [ ] Why is a list unhashable? Why is 0.1 + 0.2 not exactly 0.3?
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-2: types, objects and memory`

## Day 3: Control flow and strings

### Senior interview-derived learning objectives
- [ ] String processing, stack/queue, sliding window
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] if/elif/else
- [ ] for/while
- [ ] range
- [ ] break/continue/pass
- [ ] enumerate
- [ ] zip
- [ ] string indexing/slicing
- [ ] split/join/strip
- [ ] comprehensions

### Practical exercise
- [ ] Validate records and count words; handle empty input.

### Interview questions
- [ ] What is the difference between break and continue? Explain slicing and negative indices.
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-3: control flow and strings`

## Day 4: Collections, copying and complexity

### Senior interview-derived learning objectives
- [ ] Nested copying, hash contracts, memory profiling
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] Lists
- [ ] tuples
- [ ] sets
- [ ] dictionaries; indexing
- [ ] unpacking
- [ ] nested collections
- [ ] sorting with key
- [ ] membership
- [ ] dict.get
- [ ] set operations
- [ ] list/dict/set comprehensions
- [ ] aliasing
- [ ] shallow copy via copy.copy and deep copy via copy.deepcopy
- [ ] hashability of tuple elements
- [ ] average-case lookup complexity

### Practical exercise
- [ ] Implement deduplication, two-sum and nested copy experiments; predict outputs before running.

### Interview questions
- [ ] When does a shallow copy share nested objects? Can a tuple contain a mutable list?
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-4: collections, copying and complexity`

## Day 5: Functions, scope and exceptions

### Senior interview-derived learning objectives
- [ ] Closures, mutable defaults, argument binding
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] Parameters vs arguments
- [ ] positional/keyword/default arguments
- [ ] *args/**kwargs
- [ ] return
- [ ] LEGB scope
- [ ] lambda
- [ ] mutable default pitfall
- [ ] type hints
- [ ] docstrings
- [ ] try/except/else/finally
- [ ] raise
- [ ] custom exceptions

### Practical exercise
- [ ] Write typed validation functions and test invalid inputs.

### Interview questions
- [ ] Why is a mutable default dangerous? When does finally run?
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-5: functions, scope and exceptions`

## Day 6: Files, modules and AI-assisted review

### Senior interview-derived learning objectives
- [ ] Streaming CSV with generators and bounded memory
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] pathlib
- [ ] with/open
- [ ] context manager basics
- [ ] CSV/JSON
- [ ] encoding
- [ ] modules/packages
- [ ] __name__ guard
- [ ] environment variables
- [ ] basic logging
- [ ] AI code review and secret hygiene

### Practical exercise
- [ ] Build CSV quality analyzer; review with Codex or Claude Code after independent attempt; inspect diff.

### Interview questions
- [ ] Why use with? What is the difference between JSON and a Python dict?
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-6: files, modules and ai-assisted review`

## Day 7: Testing, revision and mock interview

### Senior interview-derived learning objectives
- [ ] Mock: explain memory leak and implement frequency counter
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] assert
- [ ] pytest basics
- [ ] normal/edge/error cases
- [ ] debugging tracebacks
- [ ] Big-O basics
- [ ] review all concepts

### Practical exercise
- [ ] Run tests, solve one unseen collection problem independently, explain code and commit documentation.

### Interview questions
- [ ] Predict nested-copy output; explain list vs tuple vs set vs dict; discuss time/space complexity.
- [ ] Explain one trade-off and record mistakes.
- Suggested commit: `day-7: testing, revision and mock interview`

## Weekly mock
15 minutes oral, 30 minutes independent coding (frequency counting or two-sum), 15 minutes review. Score correctness, complexity, testing and explanation out of 5 each; target 16/20. Revisit gaps before proceeding.

## Next topics
Week 2: OOP, decorators, iterators, generators, closures, Pydantic and API clients. Later weeks: concurrency, GIL, async, packaging, mocking and production patterns.
