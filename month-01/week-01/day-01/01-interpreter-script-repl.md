# Day 1 · Topic 1 — Python interpreter, scripts and REPL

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

Conceptually, the engine loads a and b onto the operand stack, performs addition using Python's object/type rules, and returns the result. Exact bytecode instructions depend on the CPython version. The next section on inspecting bytecode explains how to view these instructions using Python's standard library.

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

### Command-line options and arguments

A command-line argument is a value supplied when launching a program from a terminal. The shell separates the command into words (quotes group words together). Python distinguishes interpreter options from arguments passed to your program.

**Execute code directly with -c**

```bash
python -c "print(2 + 3)"
```

Expected output: 5. The -c option tells Python to execute the following string as Python source code without creating a file.

**Run a module with -m**

A module is a unit of Python code that can be imported or, when supported, executed as a program. The standard library is the collection of modules included with Python.

```bash
python -m venv --help
```

The -m option tells Python to locate and execute the named module, venv. The --help argument asks that module to display its usage instructions. The venv module creates virtual environments, explained in Topic 2. This help command does not create one.

**Pass arguments to a script**

Create a file named arguments_demo.py:

```python
import sys
print(sys.argv)
```

sys is a standard library module that exposes interpreter information. import makes the module available. sys.argv is a list (an ordered collection) of command-line arguments received by your program.

Run:

```bash
python arguments_demo.py Alice 25
```

Expected output:

```text
['arguments_demo.py', 'Alice', '25']
```

The first element, sys.argv[0], is the script name as supplied here. sys.argv[1] is Alice and sys.argv[2] is 25 as a string, not an integer. List positions start at zero. Use int(sys.argv[2]) to convert the numeric string to an integer when needed. Real programs should validate that the required arguments exist before accessing them.

Try passing a name with spaces:

```bash
python arguments_demo.py "Alice Smith" 25
```

Expected output: ['arguments_demo.py', 'Alice Smith', '25'].

Interpreter options such as -c and -m control Python itself. Script arguments after the script name are delivered to your program. Function arguments, such as 2 and 3 in add(2, 3), are values passed to a function inside Python code. These are different mechanisms. Later, argparse can help parse and validate command-line arguments.

On systems where python is unavailable, use the working py or python3 command established in Topic 0.

## 3. What is a REPL?
REPL means Read, Evaluate, Print, Loop. It is an **interactive Python shell** that lets developers enter Python code, execute it immediately, observe results and continue entering instructions while retaining session state. No Python source file needs to be created or saved.

The terminal is the application through which you access the shell; the REPL is the interactive execution environment itself.

In everyday development, use the REPL to test small pieces of logic, explore library functions, experiment with strings or JSON, and quickly inspect NumPy or Pandas behavior. Use scripts for saved, repeatable programs.

The cycle is: read an instruction, evaluate it (compile and execute), display its non-None expression result, and wait for the next instruction.

Open your terminal, type `python` (or `python3` if required), and press Enter. At the interactive prompt, try:
```python
>>> tokens = 1000
>>> tokens * 2
2000
>>> print(tokens)
1000
>>> exit()
```
To exit, type exit() or send end-of-file (EOF): Ctrl+Z followed by Enter on Windows, or Ctrl+D on macOS/Linux at an empty prompt. EOF indicates no further input; it need not be a literal character stored in a file.

The prompts and output are illustrative; type only the expressions after the prompts. The REPL retains variables during the session and displays the representation of non-None expression results automatically. A script does not automatically print bare expression results.

## 4. Compare execution environments

| Environment | Best use | State |
|---|---|---|
| REPL | Quick experiments and debugging | Retained during session |
| Script | Repeatable jobs, services and pipelines | Fresh on each ordinary invocation |
| Jupyter notebook | Data exploration, model experiments, visualization | Retained in kernel; cells can run out of order |

A notebook may work only because an earlier cell created a variable. Restart the kernel and run all cells in order to detect hidden dependencies. For production, extract reusable logic into modules and test it.

## 5. Inspect bytecode

Before writing any code, understand the tools involved:

- A module is a unit of reusable Python code. Python ships with a collection of modules called the standard library.
- `dis` is the standard library's bytecode disassembler module, not a keyword. A disassembler translates bytecode into a human-readable instruction listing. No additional installation is needed.
- `import dis` makes the module available in your program.
- `def add(a, b):` defines a function named add with two parameters; `return a + b` returns their sum.
- `dis.dis(add)` calls the dis function inside the dis module, passing the add function itself rather than calling add. It displays the function's bytecode without executing its body.
- `print(add(2, 3))` actually calls add and prints its result.

Create inspect_code.py:
```python
import dis

def add(a, b):
    return a + b

dis.dis(add)
print(add(2, 3))
```
Run `python inspect_code.py` in your terminal. Expect a listing of bytecode instructions and the final value 5. Typical instructions include LOAD_FAST (load a local variable), BINARY_OP (perform an operation such as addition in recent CPython versions), and RETURN_VALUE (return the result). These are instruction names, not Python source-code keywords. Exact instructions differ by Python version. Look for loading arguments, performing addition and returning the result.

CPython may cache bytecode for imported modules in __pycache__ as .pyc files. This can reduce compilation overhead on later imports; it does not eliminate execution. Running a file directly does not normally create a .pyc for that main script.

## 6. Hands-on exercise
1. Run 2 + 3 in the REPL. Observe 5.
2. Put only 2 + 3 in a script. Run it; observe no output.
3. Change the script to print(2 + 3). Observe 5.
4. Create a variable in the REPL, exit, restart and access it. Expect NameError.
5. Disassemble the add function above and explain the output in your own words.
6. Optional: create a notebook with two dependent cells; restart the kernel and run the second cell first. Explain the failure.

## 7. Interview questions and model answers

**Is Python compiled or interpreted?** In CPython, source is compiled to bytecode and then executed by the runtime. Python as a language does not mandate one implementation strategy.

**What happens when you run python main.py?** The runtime initializes, reads and compiles the file, then executes its top-level code in the main module. Imported modules are loaded as needed.

**What is the difference between Python and CPython?** Python defines the language; CPython implements it, primarily in C.

**Why does an expression print in a REPL but not a script?** Interactive execution uses a display hook for expression results; scripts require explicit output such as print.

**Does a .pyc file make computation faster?** It can avoid recompiling imported source when the cache is valid, but does not inherently accelerate the computation itself.

**Why can notebooks be unreliable for production?** Hidden state, out-of-order execution and undocumented dependencies can undermine reproducibility. Use clean runs, pinned dependencies, modules and tests.

**How would you debug a notebook that works but a script fails?** Restart and run all cells, check interpreter and dependency versions, working directory, environment variables and initialization order. Reproduce in a clean environment.
