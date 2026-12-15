# Day 1 · Topic 1 — Python interpreter, scripts and REPL

Estimated study time: 35–45 minutes. Examples assume Python 3 and CPython unless stated otherwise.

## Learning objectives
- Distinguish Python (the language), CPython (an implementation), the interpreter, a script and an interactive REPL.
- Explain what happens when running a Python file, including compilation to bytecode.
- Choose the appropriate execution environment for experimentation, automation and production AI.
- Reproduce the examples and answer the interview questions without memorizing definitions.

## 1. What is the interpreter?
Python is a language; CPython is its standard and widely used implementation. The interpreter is the runtime that executes Python code. In CPython, source code is parsed and compiled to a code object containing bytecode, which the evaluation machinery executes.

The execution flow (vertical, plain text for reliable rendering):

```text
Python source (.py)
        |
        v
Tokenizer and parser
        |
        v
Abstract syntax tree (AST)
        |
        v
Compiler
        |
        v
Code object (bytecode)
        |
        v
PVM / evaluation engine
        |
        v
Result or exception
```

### What is the Python Virtual Machine (PVM)?

PVM is a conceptual name for the bytecode execution machinery inside CPython, not a separate application or an independently standardized VM. CPython's evaluation engine executes instructions in code objects using execution frames and an operand stack. Frames track local variables, execution position and other execution state. The wider runtime supplies object operations, memory management and exception handling.

For example:

```python
def add(a, b):
    return a + b

print(add(10, 20))  # 30
```

Conceptually, the engine loads a and b onto the operand stack, performs addition using Python's object/type rules, and returns the result. Exact bytecode instructions depend on the CPython version. Use dis.dis(add) to inspect them.

### Python versus Java

| Concept | Python | Java |
|---|---|---|
| Language | Python | Java |
| Implementation | CPython | OpenJDK (rough analogy) |
| Compiler | CPython compiler | javac |
| Bytecode | Python bytecode | JVM bytecode |
| Execution | CPython evaluation engine | JVM execution engine (e.g. HotSpot) |

Java commonly compiles to .class files before execution. CPython commonly compiles automatically during execution startup or import. HotSpot uses interpretation and JIT compilation; traditional CPython primarily interprets bytecode, with optional JIT capabilities in some newer builds.

Interview takeaway: Python is a language, CPython is an implementation, and PVM refers to its bytecode execution machinery. Compiling and interpreting are not mutually exclusive.

Further reading: [CPython interpreter internals](https://devguide.python.org/internals/interpreter/).

Python is therefore both compiled and interpreted in the usual CPython execution model. Bytecode is not generally native machine code. Other implementations can use different execution strategies.

Check your installation:
```bash
python --version
python -c "import platform; print(platform.python_implementation())"
```
Use python3 instead if your system requires it.

## 2. What is a script?
A script is a file of Python source code. Create main.py:
```python
name = "AI Engineer"
print(f"Hello, {name}")
```
Run:
```bash
python main.py
```
Expected output: Hello, AI Engineer

The file is compiled before its top-level code executes. Syntax errors in that file can prevent execution entirely; runtime errors can occur after earlier statements have executed. Each ordinary command-line invocation starts a fresh process.

## 3. What is a REPL?
REPL means Read, Evaluate, Print, Loop. Start it with python and enter:
```python
>>> tokens = 1000
>>> tokens * 2
2000
>>> print(tokens)
1000
>>> exit()
```
The prompts and output are illustrative; type only the expressions after the prompts. The REPL retains variables during the session and displays the representation of non-None expression results automatically. A script does not automatically print bare expression results.

## 4. Compare execution environments

| Environment | Best use | State |
|---|---|---|
| REPL | Quick experiments and debugging | Retained during session |
| Script | Repeatable jobs, services and pipelines | Fresh on each ordinary invocation |
| Jupyter notebook | Data exploration, model experiments, visualization | Retained in kernel; cells can run out of order |

A notebook may work only because an earlier cell created a variable. Restart the kernel and run all cells in order to detect hidden dependencies. For production, extract reusable logic into modules and test it.

## 5. Inspect bytecode
Create inspect_code.py:
```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
print(add(2, 3))
```
Run python inspect_code.py. Expect a listing of bytecode instructions and the final value 5. Exact instructions differ by Python version. Look for loading arguments, performing addition and returning the result.

CPython may cache bytecode for imported modules in __pycache__ as .pyc files. This can reduce compilation overhead on later imports; it does not eliminate execution. Running a file directly does not normally create a .pyc for that main script.

## 6. Java comparison (optional)
Java commonly compiles source to JVM bytecode before launching the JVM. CPython commonly compiles source to Python bytecode as part of execution. Both have runtime machinery, but their bytecode, type systems and optimization strategies differ.

## 7. Hands-on exercise
1. Run 2 + 3 in the REPL. Observe 5.
2. Put only 2 + 3 in a script. Run it; observe no output.
3. Change the script to print(2 + 3). Observe 5.
4. Create a variable in the REPL, exit, restart and access it. Expect NameError.
5. Disassemble the add function above and explain the output in your own words.
6. Optional: create a notebook with two dependent cells; restart the kernel and run the second cell first. Explain the failure.

## 8. Interview questions and model answers

**Is Python compiled or interpreted?** In CPython, source is compiled to bytecode and then executed by the runtime. Python as a language does not mandate one implementation strategy.

**What happens when you run python main.py?** The runtime initializes, reads and compiles the file, then executes its top-level code in the main module. Imported modules are loaded as needed.

**What is the difference between Python and CPython?** Python defines the language; CPython implements it, primarily in C.

**Why does an expression print in a REPL but not a script?** Interactive execution uses a display hook for expression results; scripts require explicit output such as print.

**Does a .pyc file make computation faster?** It can avoid recompiling imported source when the cache is valid, but does not inherently accelerate the computation itself.

**Why can notebooks be unreliable for production?** Hidden state, out-of-order execution and undocumented dependencies can undermine reproducibility. Use clean runs, pinned dependencies, modules and tests.

**How would you debug a notebook that works but a script fails?** Restart and run all cells, check interpreter and dependency versions, working directory, environment variables and initialization order. Reproduce in a clean environment.

## 9. Resources
- [Python tutorial: using the interpreter](https://docs.python.org/3/tutorial/interpreter.html)
- [Python execution model](https://docs.python.org/3/reference/executionmodel.html)
- [Bytecode disassembler](https://docs.python.org/3/library/dis.html)
- [Compiled Python files](https://docs.python.org/3/tutorial/modules.html#compiled-python-files)
- [Interactive display hook](https://docs.python.org/3/library/sys.html#sys.displayhook)
- [CS50P lecture 0](https://cs50.harvard.edu/python/2022/weeks/0/)
- [Jupyter Notebook documentation](https://jupyter-notebook.readthedocs.io/en/stable/)

## Completion checklist
- [ ] Explain the execution lifecycle without notes.
- [ ] Demonstrate REPL versus script output and state.
- [ ] Explain bytecode and the limits of .pyc caching.
- [ ] Explain notebook reproducibility risks.
- [ ] Commit your exercise files and notes.

Suggested commit: `day-1: demonstrate Python execution environments`

Interview questions are representative practice, not verified company-specific questions. External links are references; examples are supplied with expected behavior but have not been executed as part of this lesson creation.
