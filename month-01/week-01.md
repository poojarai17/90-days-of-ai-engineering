# Week 1: Python fundamentals, Git and AI coding assistants

Study resource: https://cs50.harvard.edu/python/
Reference: https://docs.python.org/3/tutorial/
Copy semantics: https://docs.python.org/3/library/copy.html

Daily budget: 90 min concepts, 90 min hands-on, 45 min interview practice, 15 min notes and commit. Treat the topics as first-pass coverage, revisit difficult concepts in later weeks.

## Day 1: Setup, syntax and Git

### Topic-specific learning resources
- [Start here: install Python and configure your editor](week-01/day-01/00-python-setup.md)
- [Interpreter, script, REPL — complete study guide](week-01/day-01/01-interpreter-script-repl.md)
- [Remaining Day 1 topics — syntax, imports, environments and Git study guide](week-01/day-01/02-syntax-environment-git.md)
- [Official reference: using the Python interpreter](https://docs.python.org/3/tutorial/interpreter.html)
- [Indentation, comments, identifiers, keywords](https://docs.python.org/3/reference/lexical_analysis.html)
- [print/input](https://docs.python.org/3/library/functions.html)
- [Imports](https://docs.python.org/3/tutorial/modules.html)
- [venv and pip](https://docs.python.org/3/tutorial/venv.html)
- [Git status/add/commit](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [gitignore](https://git-scm.com/docs/gitignore)
- [Video: CS50P functions and variables](https://cs50.harvard.edu/python/2022/weeks/0/)

### Senior interview-derived learning objectives
- [ ] Explain interpreter versus script and isolated environments
- [ ] Explain the underlying mechanism, tradeoffs and a failure case; implement or demonstrate the relevant concept independently.


### Study checklist
- [ ] Install Python and verify the interpreter version
- [ ] Configure an editor and run hello.py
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

### Topic-specific learning resources
- [Types, truthiness, operators, hashability](https://docs.python.org/3/library/stdtypes.html)
- [Identity, equality, references, mutability](https://docs.python.org/3/reference/datamodel.html)
- [Type conversion](https://docs.python.org/3/library/functions.html)
- [Floating point](https://docs.python.org/3/tutorial/floatingpoint.html)
- [f-strings](https://docs.python.org/3/tutorial/inputoutput.html)
- [Reference counting](https://docs.python.org/3/library/sys.html#sys.getrefcount)
- [Cyclic GC](https://docs.python.org/3/library/gc.html)
- [Memory profiling and retained allocations](https://docs.python.org/3/library/tracemalloc.html)

### Senior interview-derived learning objectives
- [ ] Reference counting, cyclic GC, tracemalloc
- [ ] Diagnose retained objects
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

### Topic-specific learning resources
- [Conditions, loops, range, break/continue/pass](https://docs.python.org/3/tutorial/controlflow.html)
- [Strings, indexing, slicing, split/join/strip](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
- [enumerate and zip](https://docs.python.org/3/library/functions.html)
- [Comprehensions, stacks and queues](https://docs.python.org/3/tutorial/datastructures.html)
- [Sliding window practice](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
- [Video: conditionals](https://cs50.harvard.edu/python/2022/weeks/1/)
- [Video: loops](https://cs50.harvard.edu/python/2022/weeks/2/)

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

### Topic-specific learning resources
- [Lists, tuples, sets, dictionaries, unpacking, comprehensions](https://docs.python.org/3/tutorial/datastructures.html)
- [Sorting and key](https://docs.python.org/3/howto/sorting.html)
- [Membership, dict.get, set operations](https://docs.python.org/3/library/stdtypes.html)
- [Aliasing, shallow and deep copy](https://docs.python.org/3/library/copy.html)
- [Hash contracts and tuple hashability](https://docs.python.org/3/reference/datamodel.html#object.__hash__)
- [Hash tables and collisions](https://docs.python.org/3/faq/design.html#how-are-dictionaries-implemented-in-cpython)
- [Complexity](https://wiki.python.org/moin/TimeComplexity)
- [LRU cache](https://docs.python.org/3/library/functools.html#functools.lru_cache)

### Senior interview-derived learning objectives
- [ ] Nested copying, hash contracts, memory profiling
- [ ] Hash tables, collision handling, amortized complexity; implement LRU as a stretch exercise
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

### Topic-specific learning resources
- [Arguments, defaults, lambda, return, docstrings](https://docs.python.org/3/tutorial/controlflow.html#defining-functions)
- [Scope, closures, binding](https://docs.python.org/3/reference/executionmodel.html)
- [Type hints](https://docs.python.org/3/library/typing.html)
- [Exceptions and custom exceptions](https://docs.python.org/3/tutorial/errors.html)
- [Video: exceptions](https://cs50.harvard.edu/python/2022/weeks/3/)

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

### Topic-specific learning resources
- [pathlib](https://docs.python.org/3/library/pathlib.html)
- [open, encoding, with](https://docs.python.org/3/tutorial/inputoutput.html)
- [Context managers](https://docs.python.org/3/library/contextlib.html)
- [CSV](https://docs.python.org/3/library/csv.html)
- [JSON](https://docs.python.org/3/library/json.html)
- [Modules, packages, __name__](https://docs.python.org/3/tutorial/modules.html)
- [Environment variables](https://docs.python.org/3/library/os.html#os.environ)
- [Logging](https://docs.python.org/3/howto/logging.html)
- [Generators and streaming](https://docs.python.org/3/tutorial/classes.html#generators)
- [Secret hygiene](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
- [Video: file I/O](https://cs50.harvard.edu/python/2022/weeks/6/)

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

### Topic-specific learning resources
- [assert](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement)
- [pytest and edge cases](https://docs.pytest.org/en/stable/getting-started.html)
- [Tracebacks](https://docs.python.org/3/tutorial/errors.html)
- [Big-O](https://wiki.python.org/moin/TimeComplexity)
- [Frequency counting](https://docs.python.org/3/library/collections.html#collections.Counter)
- [Video: unit tests](https://cs50.harvard.edu/python/2022/weeks/5/)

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
