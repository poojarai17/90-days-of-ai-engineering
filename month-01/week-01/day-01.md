# Day 1 — Python setup, interpreter, syntax, environments and Git

## Contents

- [1. Python installation and project setup](#1-python-installation-and-project-setup)
  - [1.1 Install Python](#11-install-python)
  - [1.2 Verify installation](#12-verify-installation)
  - [1.3 Set up an editor](#13-set-up-an-editor)
  - [1.4 Create your first Python project](#14-create-your-first-python-project)
  - [1.5 Prepare two separate projects for the virtual environment exercise](#15-prepare-two-separate-projects-for-the-virtual-environment-exercise)
- [2. Interpreter, scripts and REPL](#2-interpreter-scripts-and-repl)
  - [2.1 What is the interpreter?](#21-what-is-the-interpreter)
  - [2.2 What is a script?](#22-what-is-a-script)
  - [2.3 What is a REPL?](#23-what-is-a-repl)
  - [2.4 Compare execution environments](#24-compare-execution-environments)
  - [2.5 Inspect bytecode](#25-inspect-bytecode)
  - [2.6 Hands-on exercise](#26-hands-on-exercise)
  - [2.7 Interview questions and model answers](#27-interview-questions-and-model-answers)
- [3. Syntax, environments and Git](#3-syntax-environments-and-git)
  - [3.1 Indentation, comments, identifiers and keywords](#31-indentation-comments-identifiers-and-keywords)
  - [3.2 Input and output — built-in functions](#32-input-and-output--built-in-functions)
  - [3.3 Imports](#33-imports)
  - [3.4 Virtual environments and pip](#34-virtual-environments-and-pip)
  - [3.5 Git and gitignore](#35-git-and-gitignore)

---

## 1. Python installation and project setup

**In this section**

- [1.1 Install Python](#11-install-python)
- [1.2 Verify installation](#12-verify-installation)
- [1.3 Set up an editor](#13-set-up-an-editor)
- [1.4 Create your first Python project](#14-create-your-first-python-project)
- [1.5 Prepare two separate projects for the virtual environment exercise](#15-prepare-two-separate-projects-for-the-virtual-environment-exercise)


### 1.1 Install Python
Use CPython 3.12 or 3.13 as a conservative starting point for this course; later AI libraries may have their own version requirements.

- Windows: download Python from https://www.python.org/downloads/windows/. If the installer offers an option to add Python to PATH, enable it. PATH is the list of directories your operating system searches for executable commands.
- macOS: use the installer from https://www.python.org/downloads/macos/. Use python3 in Terminal.
- Ubuntu/Debian: open Terminal and run sudo apt update followed by sudo apt install python3 python3-venv python3-pip. Do not replace the operating system's Python.

### 1.2 Verify installation
Open PowerShell on Windows or Terminal on macOS/Linux. A terminal is an application for entering commands.

Windows:
```powershell
py --version
py -c "import sys; print(sys.executable)"
```
macOS/Linux:
```bash
python3 --version
python3 -c "import sys; print(sys.executable)"
```
Expect a Python 3 version and the path to its executable. The -c option executes the supplied Python code; sys is a standard library module exposing interpreter information. If py is unavailable on Windows, try python --version instead. If neither works, revisit installation and reopen the terminal.

Throughout the course, replace python with py or python3 if your system requires it.

### 1.3 Set up an editor
Install VS Code from https://code.visualstudio.com/ and the Microsoft Python extension from its Extensions panel.

### 1.4 Create your first Python project
A project is a directory (folder) containing source files and any related configuration, data, or dependencies. A basic Python project needs no special initialization command.

1. In File Explorer (Windows) or Finder (macOS), or your Linux file manager, create a folder named `ai-engineering-practice` in a location you can find again.
2. In VS Code, choose File > Open Folder and select that folder.
3. In the VS Code Explorer panel, choose New File and name it `hello.py`. The .py extension identifies a Python source file.
4. Enter the following code and save it:

```python
print("Hello, Python!")
```

print is a built-in function that displays output.

Your project now looks like this:

```text
ai-engineering-practice/
    hello.py
```

5. Open the command palette and choose Python: Select Interpreter. Select your installed Python 3 interpreter.
6. Choose Terminal > New Terminal in VS Code. The terminal normally opens in your project directory. Verify this before running commands.

Windows PowerShell:

```powershell
Get-Location
Get-ChildItem
```

macOS/Linux:

```bash
pwd
ls
```

Get-Location and pwd display the current working directory (the folder relative commands operate in). Get-ChildItem and ls list its contents. Confirm that the path ends in ai-engineering-practice and that hello.py is listed. If not, reopen the correct folder in VS Code and start a new terminal.

7. Run the file.

Windows PowerShell:

```powershell
py hello.py
```

macOS/Linux:

```bash
python3 hello.py
```

**Expected output:** Hello, Python!

### 1.5 Prepare two separate projects for the virtual environment exercise
Create two sibling folders using your file manager: project-a and project-b. Open each separately in VS Code and create a main.py file in each, using the same print example above. Save and run each file from its own project terminal.

```text
project-a/
    main.py
project-b/
    main.py
```

These are independent projects. Later, in the Virtual environments and pip section below, you will create a separate virtual environment inside each folder, activate it, and install its own dependencies. Do not create the environments yet; the next lesson explains those commands in order.

- [ ] Editor configured with the correct interpreter.
- [ ] hello.py executed successfully.
- [ ] Both practice projects created and their main.py files executed from their respective directories.


---

## 2. Interpreter, scripts and REPL

**In this section**

- [2.1 What is the interpreter?](#21-what-is-the-interpreter)
- [2.2 What is a script?](#22-what-is-a-script)
- [2.3 What is a REPL?](#23-what-is-a-repl)
- [2.4 Compare execution environments](#24-compare-execution-environments)
- [2.5 Inspect bytecode](#25-inspect-bytecode)
- [2.6 Hands-on exercise](#26-hands-on-exercise)
- [2.7 Interview questions and model answers](#27-interview-questions-and-model-answers)


### 2.1 What is the interpreter?

**In this section**

- [2.1.1 What is the Python Virtual Machine (PVM)?](#211-what-is-the-python-virtual-machine-pvm)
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

#### 2.1.1 What is the Python Virtual Machine (PVM)?

PVM is a conceptual name for the bytecode execution machinery inside CPython, not a separate application or an independently standardized VM. CPython's evaluation engine executes instructions in code objects using execution frames and an operand stack. Frames track local variables, execution position and other execution state. The wider runtime supplies object operations, memory management and exception handling.

For example:

```python
def add(a, b):
    return a + b

print(add(10, 20))  # 30
```

Conceptually, the engine loads a and b onto the operand stack, performs addition using Python's object/type rules, and returns the result. Exact bytecode instructions depend on the CPython version. The next section on inspecting bytecode explains how to view these instructions using Python's standard library.

### 2.2 What is a script?

**In this section**

- [2.2.1 Command-line options and arguments](#221-command-line-options-and-arguments)
A script is a file of Python source code. Create main.py:
```python
name = "AI Engineer"
print("Hello,", name)
```
Run:
```bash
python main.py
```
**Expected output:** Hello, AI Engineer

The file is compiled before its top-level code executes. Syntax errors in that file can prevent execution entirely; runtime errors can occur after earlier statements have executed. Each ordinary command-line invocation starts a fresh process.

#### 2.2.1 Command-line options and arguments

A command-line argument is a value supplied when launching a program from a terminal. The shell separates the command into words (quotes group words together). Python distinguishes interpreter options from arguments passed to your program.

**Execute code directly with -c**

```bash
python -c "print(2 + 3)"
```

**Expected output:** 5. The -c option tells Python to execute the following string as Python source code without creating a file.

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

**Expected output:**

```text
['arguments_demo.py', 'Alice', '25']
```

The first element, sys.argv[0], is the script name as supplied here. sys.argv[1] is Alice and sys.argv[2] is 25 as a string, not an integer. List positions start at zero. Use int(sys.argv[2]) to convert the numeric string to an integer when needed. Real programs should validate that the required arguments exist before accessing them.

Try passing a name with spaces:

```bash
python arguments_demo.py "Alice Smith" 25
```

**Expected output:** ['arguments_demo.py', 'Alice Smith', '25'].

Interpreter options such as -c and -m control Python itself. Script arguments after the script name are delivered to your program. Function arguments, such as 2 and 3 in add(2, 3), are values passed to a function inside Python code. These are different mechanisms. Later, argparse can help parse and validate command-line arguments.

On systems where python is unavailable, use the working py or python3 command established in Topic 0.

### 2.3 What is a REPL?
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

### 2.4 Compare execution environments

| Environment | Best use | State |
|---|---|---|
| REPL | Quick experiments and debugging | Retained during session |
| Script | Repeatable jobs, services and pipelines | Fresh on each ordinary invocation |
| Jupyter notebook | Data exploration, model experiments, visualization | Retained in kernel; cells can run out of order |

A notebook may work only because an earlier cell created a variable. Restart the kernel and run all cells in order to detect hidden dependencies. For production, extract reusable logic into modules and test it.

### 2.5 Inspect bytecode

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

### 2.6 Hands-on exercise
1. Run 2 + 3 in the REPL. Observe 5.
2. Put only 2 + 3 in a script. Run it; observe no output.
3. Change the script to print(2 + 3). Observe 5.
4. Create a variable in the REPL, exit, restart and access it. Expect NameError.
5. Disassemble the add function above and explain the output in your own words.
6. Optional: create a notebook with two dependent cells; restart the kernel and run the second cell first. Explain the failure.

### 2.7 Interview questions and model answers

**Is Python compiled or interpreted?** In CPython, source is compiled to bytecode and then executed by the runtime. Python as a language does not mandate one implementation strategy.

**What happens when you run python main.py?** The runtime initializes, reads and compiles the file, then executes its top-level code in the main module. Imported modules are loaded as needed.

**What is the difference between Python and CPython?** Python defines the language; CPython implements it, primarily in C.

**Why does an expression print in a REPL but not a script?** Interactive execution uses a display hook for expression results; scripts require explicit output such as print.

**Does a .pyc file make computation faster?** It can avoid recompiling imported source when the cache is valid, but does not inherently accelerate the computation itself.

**Why can notebooks be unreliable for production?** Hidden state, out-of-order execution and undocumented dependencies can undermine reproducibility. Use clean runs, pinned dependencies, modules and tests.

**How would you debug a notebook that works but a script fails?** Restart and run all cells, check interpreter and dependency versions, working directory, environment variables and initialization order. Reproduce in a clean environment.


---

## 3. Syntax, environments and Git

**In this section**

- [3.1 Indentation, comments, identifiers and keywords](#31-indentation-comments-identifiers-and-keywords)
- [3.2 Input and output — built-in functions](#32-input-and-output--built-in-functions)
- [3.3 Imports](#33-imports)
- [3.4 Virtual environments and pip](#34-virtual-environments-and-pip)
- [3.5 Git and gitignore](#35-git-and-gitignore)


### 3.1 Indentation, comments, identifiers and keywords

**In this section**

- [3.1.1 What is an identifier?](#311-what-is-an-identifier)
- [3.1.2 What is a keyword?](#312-what-is-a-keyword)
- [3.1.3 Identifier rules](#313-identifier-rules)
**Learning objective:** understand how Python recognizes blocks and names. Indentation is syntax, not decoration. Use four spaces per level as recommended by PEP 8 (Python's style guide); exactly four spaces is a convention, not a language requirement. Mixing tabs and spaces can cause TabError. A comment is explanatory text ignored during execution; it begins with # outside strings.

#### 3.1.1 What is an identifier?
An identifier is a name used to refer to something in a program, such as a variable (a name bound to a value), function, class or module. In `age = 30`, `age` is the identifier. In `token_count = 100`, `token_count` is the identifier.

#### 3.1.2 What is a keyword?
A keyword is a word with special grammatical meaning in Python, such as `if`, `else`, `for` or `class`. Reserved keywords cannot be used as ordinary identifiers.

#### 3.1.3 Identifier rules
- Letters and underscores can start a name; digits can appear after the first character. Python also supports many Unicode letters.
- Spaces and hyphens are not allowed.
- Names are case-sensitive: `age`, `Age` and `AGE` are distinct.
- Reserved keywords cannot be identifiers. Soft keywords have special meaning only in certain contexts.

Examples: `age`, `_count`, `token_count2` are valid; `2count`, `token-count`, `class` are not valid variable names.

The standard-library `keyword` module provides `iskeyword()` to check reserved keywords. The string method `isidentifier()` checks whether text has valid identifier syntax; it does not reject reserved keywords, so both checks are needed to validate an ordinary variable name.

```python
import keyword
if True:
    token_count = 100
    print(token_count)
print(keyword.iskeyword("class"))
print("token_count".isidentifier())
```
**Expected output:** 100, True, True on separate lines.

**Practice:** remove the indentation and explain IndentationError. Try naming a variable class.

**Interview check:** Why does Python require indentation? It uses indentation to delimit suites rather than braces. Are soft keywords always reserved? No, their meaning depends on grammatical context.
[Reference](https://docs.python.org/3/reference/lexical_analysis.html)

### 3.2 Input and output — built-in functions

**In this section**

- [3.2.1 print()](#321-print)
- [3.2.2 input()](#322-input)

Built-ins are available without importing a module. A function performs an operation when called. Arguments are values passed to it; parameters are the named inputs it accepts.

#### 3.2.1 print()

The built-in function `print()` displays values, normally in your terminal. A function is a reusable operation; an argument is a value supplied to it.

##### A. Values to print (objects)

An object is a Python value with a type, such as a string or an integer. You can pass zero, one or multiple values to print. Python converts them to text for display.

```python
name = "Alice"
print("Hello")
print(name)
print(10 + 20)
print("Hello", name)
print("Hello " + name)
print(f"Hello, {name}")
```

**Expected output:**

```text
Hello
Alice
30
Hello Alice
Hello Alice
Hello, Alice
```

The plus joins strings; an f-string starts with f and evaluates expressions inside braces. A call to `print()` with no arguments prints a blank line.

##### B. sep — separator between values

A separator is text inserted between successive values. The default is one space. A keyword argument is an argument supplied by name, such as `sep="/"`.

```python
print("AI", "ML")
print("AI", "ML", sep="/")
print("AI", "ML", sep="")
```

**Expected output:**

```text
AI ML
AI/ML
AIML
```

Use sep to control how multiple values are joined for display.

##### C. end — text after the last value

By default print adds a newline, represented by the escape sequence `\n`, which moves output to the next line. An empty string contains no characters.

```python
print("A", end="")
print("B")
print("C", end="!")
print("D")
```

**Expected output:**

```text
AB
C!D
```

Use end when several print calls should produce output on the same line.

##### D. file — output destination

Standard output is the normal destination for program output, usually your terminal. A writable text stream is an object that accepts text through a write operation. The special Python value `None` represents the absence of a value; passing `file=None` selects standard output.

```python
print("Hello", file=None)
```

**Expected output:** Hello in the terminal.

You can also redirect output to a file:

```python
with open("output.txt", "w", encoding="utf-8") as destination:
    print("Hello", file=destination)
```

**Expected result:** output.txt contains Hello followed by a newline, rather than displaying Hello in the terminal. Here open opens a file, w selects write mode (overwriting existing contents), encoding specifies how text is stored, and with closes the file automatically. File handling is covered fully on Day 6.

##### E. flush — control buffering

A buffer is temporary storage for output before it is sent to its destination. Flushing requests that pending output be written immediately. True and False are Python's Boolean values.

```python
print("Working...", flush=True)
```

**Expected output:** Working... is sent to the output stream immediately, rather than waiting for its buffer to fill. This is useful for progress messages, especially when output is redirected. The default is False; terminals may already flush on a newline.

##### F. Complete function signature

Now that the individual arguments are familiar, here is the documented signature:

```python
print(*objects, sep=' ', end='\n', file=None, flush=False)
```

- A signature describes the arguments a function accepts.
- The asterisk in *objects means any number of positional arguments (values supplied without an argument name).
- sep, end, file and flush are keyword-only arguments: supply them by name.
- Values after the equals signs are defaults, used when the corresponding argument is omitted.
- print returns None: it displays text as a side effect rather than returning that text to the caller.

```python
result = print("Hello")
print(result)
```

**Expected output:**

```text
Hello
None
```

#### 3.2.2 input()
`input(prompt='')` displays an optional prompt, reads a line and returns text without the trailing newline.
```python
name = input("Name: ")
print("Hello", name)
```
Entering Alice displays Hello Alice. Numeric input is still text. Convert explicitly using int or float (Day 2). EOF raises EOFError.

```python
tokens = int(input("Tokens: "))
print(f"Estimated cost: {tokens * 0.002:.2f}")
```
int converts integer text; the f-string evaluates the expression and .2f formats the result to two decimal places. Input 1000 produces Estimated cost: 2.00. Invalid integer text raises ValueError. Exceptions are covered on Day 5.

[Official built-in functions reference](https://docs.python.org/3/library/functions.html)

### 3.3 Imports

**In this section**

- [3.3.1 What is a module?](#331-what-is-a-module)
- [3.3.2 What is a namespace?](#332-what-is-a-namespace)
- [3.3.3 What is import-time execution?](#333-what-is-import-time-execution)
- [3.3.4 Combined example](#334-combined-example)
- [3.3.5 Importing a specific function](#335-importing-a-specific-function)
**Learning objective:** understand how Python organizes reusable code, keeps names separate, and loads code from other modules.

#### 3.3.1 What is a module?
A module is a unit of Python code containing definitions or statements, often stored in a .py file. For example, calculator.py can contain a function called add. The statement `import calculator` loads the module and binds the name calculator in the importing code. Not all modules are Python source files; some are built into the interpreter or implemented as compiled extensions.

**Example — module**

Create `calculator.py`:
```python
def add(a, b):
    return a + b
```
Create `main.py` beside it:
```python
import calculator
print(calculator.add(2, 3))
```
Run main.py. Output: `5`. Here calculator is the module containing reusable code.

#### 3.3.2 What is a namespace?
A namespace is a mapping between names and the objects they refer to. Each module has its own global namespace. If helper.py and main.py both define count, their names do not conflict. After importing helper, use `helper.count` to access its count. The dot accesses an attribute of the module.

**Example — namespace**

Create `settings.py`:
```python
count = 10
```
Create `main.py` beside it:
```python
import settings
count = 20
print(settings.count)
print(count)
```
Output: `10` followed by `20` on separate lines. Both names are count, but they belong to different module namespaces.

#### 3.3.3 What is import-time execution?
Top-level code is code outside function or class bodies, at the module level. On the first successful ordinary import in a running Python process, Python executes the module's top-level code. A function definition creates a function object, but its body runs only when called.

**Example — import-time execution**

Create `startup.py`:
```python
print("Module loaded")

def greet():
    print("Hello")
```
Create `main.py` beside it:
```python
import startup
import startup
print("Before function call")
startup.greet()
```
**Expected output:**
```text
Module loaded
Before function call
Hello
```
The top-level print executes on the first import; the second import normally uses the cached module. The function body runs only when greet is called.

#### 3.3.4 Combined example

For example, create helper.py:
```python
count = 10
print("Loading helper")

def double(x):
    return x * 2
```
Create main.py in the same directory:
```python
import helper
count = 20
print(helper.count)
print(count)
print(helper.double(5))
import helper
```
Run main.py in a fresh Python process. Expected output:
```text
Loading helper
10
20
10
```
The second import normally reuses the already loaded module. Python keeps a cache (a collection of previously loaded modules) called sys.modules, available through the standard-library sys module. Explicit reloading is an exception to the usual once-per-process behavior.

In production AI systems, avoid unintentionally loading large models, making network requests or connecting to databases during import. Such side effects (observable actions beyond defining names) can slow startup and make testing harder. Prefer explicit initialization when appropriate.

In short: a module organizes code, a namespace organizes names, and import-time execution describes what happens when a module is loaded.

#### 3.3.5 Importing a specific function
The following separate exercise replaces the previous example files. The from-import syntax binds the selected function directly in the importing module's namespace.

Create helper.py:
```python
def double(x):
    return x * 2
```
Create main.py beside it:
```python
from helper import double
print(double(5))
```
Run python main.py; expected 10.

**Practice:** add print("loaded") to helper.py and import helper twice in a fresh script. Observe one initial message.

**Interview check:** What causes circular import failures? Modules may access names in partially initialized modules. Avoid cyclic dependencies and unnecessary import-time work.
[Reference](https://docs.python.org/3/tutorial/modules.html)

### 3.4 Virtual environments and pip

**In this section**

- [3.4.1 Why do we need a virtual environment?](#341-why-do-we-need-a-virtual-environment)
- [3.4.2 What is pip?](#342-what-is-pip)
- [3.4.3 Understanding the commands](#343-understanding-the-commands)
- [3.4.4 First-time setup (create once)](#344-first-time-setup-create-once)
- [3.4.5 Activate the environment (each new terminal session)](#345-activate-the-environment-each-new-terminal-session)
- [3.4.6 Verify and install packages](#346-verify-and-install-packages)
- [3.4.7 Reuse the existing environment tomorrow](#347-reuse-the-existing-environment-tomorrow)
- [3.4.8 Example: two projects with different dependencies](#348-example-two-projects-with-different-dependencies)
**Learning objective:** isolate project dependencies and ensure pip targets the intended interpreter.

#### 3.4.1 Why do we need a virtual environment?
A library is reusable code. A package is a distributable unit of software that can be installed. A dependency is software that your project needs to work. NumPy, for example, is a library for numerical computation.

Imagine two AI projects on the same computer:
- Project A requires NumPy 1.26.4.
- Project B requires NumPy 2.2.6.

Installing both versions into the same environment can cause conflicts. A virtual environment gives each project its own installed packages and Python executable (often linked to an existing installation). It does not require installing Python from scratch and is not an operating-system security sandbox.

#### 3.4.2 What is pip?
pip is Python's package installer. It downloads and installs packages and their required dependencies, typically from the Python Package Index (PyPI), an online package repository.

A virtual environment determines which project environment is used; pip installs packages into the environment associated with the interpreter used to run it. Activation changes the terminal's PATH so that the virtual environment's Python is selected by default. Activation is convenient but not mandatory.

#### 3.4.3 Understanding the commands
##### Breaking down `python -m venv .venv`

| Part | Meaning |
| --- | --- |
| `python` | Starts the Python interpreter. |
| `-m` | Tells Python to execute a module as a program. |
| `venv` | The standard-library module that creates virtual environments. |
| `.venv` | The destination directory where the environment is created. |

The first venv is a module name; the second, .venv, is a directory name. You can choose another name, for example `python -m venv myenv`. The name .venv is a common convention.

The command creates a directory containing a Python executable (which may be a link to an existing installation), configuration files, a location for installed packages and activation scripts.

**Creating is not activating.** This command creates the environment but does not change which interpreter your terminal uses. Activation is a separate step using the platform-specific commands in the next setup section.

##### Other commands
- `python -m pip install numpy`: runs pip using the selected interpreter and installs NumPy.
- `python -m pip freeze`: lists installed distributions in a format commonly used to record dependency versions.
- `deactivate`: restores the terminal's previous PATH after activation.

In AI engineering, isolation matters because libraries such as PyTorch, TensorFlow, NumPy and Transformers may have different compatibility requirements. Virtual environments isolate packages, but do not automatically resolve incompatible requirements within one project.

#### 3.4.4 First-time setup (create once)

Open a terminal in your project directory. The relative path .venv creates the environment inside the current directory. Multiple projects can share an environment, but separate environments are recommended to avoid dependency conflicts.

```bash
python -m venv .venv
```

#### 3.4.5 Activate the environment (each new terminal session)

**Windows PowerShell:**
The command below runs the automatically generated Activate.ps1 PowerShell script inside the Scripts folder of .venv. The initial .\\ means the current directory.
```powershell
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux (Bash or Zsh):**
```bash
source .venv/bin/activate
```

Run only the command for your shell. The source command executes the activation script in the current shell so its PATH changes persist. On Windows, the PowerShell script performs the equivalent setup. Activation prepends the environment's executable directory to PATH, so python normally selects the virtual environment. The prompt may show (.venv). Activation is optional if you invoke the environment's Python executable directly.

#### 3.4.6 Verify and install packages

After activation, on either platform:
```bash
python -m pip --version
python -c "import sys; print(sys.executable)"
python -m pip install numpy
python -m pip freeze
```
The first two commands verify pip and interpreter paths; they do not activate anything. Expected: both paths refer to .venv.

#### 3.4.7 Reuse the existing environment tomorrow

Closing the terminal or shutting down the laptop does not delete .venv or its installed packages. Activation is session-specific.

1. Open a new terminal and navigate to the same project directory.
2. Activate the existing environment using the Windows or macOS/Linux command above.
3. Verify with python -m pip --version if needed.
4. Run your Python program. Do not recreate the environment or reinstall packages unless necessary.

Run `deactivate` when finished to restore the previous PATH. This does not delete packages or the environment. An editor may activate the selected environment automatically.

#### 3.4.8 Example: two projects with different dependencies
Using Python 3.12 or 3.13 for general coursework is reasonable, but use Python 3.12 for this particular example because NumPy 1.26.4 does not support Python 3.13.

In Project A's directory, run:
```bash
python -m venv .venv
```
Activate it using the command for your shell from the preceding section, then run:
```bash
python -m pip install numpy==1.26.4
python -m pip show numpy
deactivate
```
In Project B's separate directory, create and activate another .venv, then run:
```bash
python -m pip install numpy==2.2.6
python -m pip show numpy
deactivate
```
**Expected output:** Project A reports version 1.26.4 and Project B reports 2.2.6. The double equals pins an exact package version. These installation examples require internet access and compatible packages; they have not been independently executed.


**Practice:** create a second environment and compare interpreter paths. Never commit .venv.

**Interview check:** Why python -m pip? It selects pip using the chosen Python interpreter. Is venv a security sandbox? No; it isolates Python dependencies, not OS permissions.
[Reference](https://docs.python.org/3/tutorial/venv.html)

### 3.5 Git and gitignore

**In this section**

- [3.5.1 Interactive Git learning resources](#351-interactive-git-learning-resources)
- [3.5.2 Advanced Git practice roadmap](#352-advanced-git-practice-roadmap)
**Learning objective:** distinguish working tree, staging area, local history and remote. A commit records staged changes; push transfers commits to a remote.
Create .gitignore containing:
```text
.venv/
__pycache__/
.env
```
In your local clone, after creating the exercises:
```bash
git status
git add main.py helper.py .gitignore
git diff --cached
git commit -m "day-1: practice syntax imports and environment"
git status
```
**Expected output:** a new local commit, with no staged changes afterward if no other files changed.

**Practice:** modify main.py and compare git diff with git diff --cached before and after staging.

**Interview check:** Does gitignore remove tracked secrets? No. Remove tracked files appropriately and rotate exposed credentials; history may still contain them. What is the difference between commit and push? Local snapshot versus transferring commits to a remote.
[Git reference](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)


#### 3.5.1 Interactive Git learning resources

- [Learn Git Branching](https://learngitbranching.js.org/) — recommended first. Enter Git commands and observe the commit graph change.
- [Visualizing Git](https://git-school.github.io/visualizing-git/) — experiment with branches and commits in a visual sandbox.
- [Pro Git](https://git-scm.com/book/en/v2) — deeper explanations of Git internals, branching and collaboration.

#### 3.5.2 Advanced Git practice roadmap

Use a disposable repository or simulator rather than a shared production branch.

| Concept | Command to explore | What to observe |
| --- | --- | --- |
| Branching | `git switch -c feature` | A new branch pointing to the current commit |
| Merge | `git merge feature` | Integration of histories; a merge commit when needed |
| Rebase | `git rebase main` | Replay of branch commits onto main, producing new commit IDs for rewritten commits |
| Interactive rebase | `git rebase -i HEAD~3` | Reordering, squashing or editing recent commits |
| Cherry-pick | `git cherry-pick <commit>` | Applying a selected commit's changes |
| Revert | `git revert <commit>` | A new commit undoing earlier changes |
| Reset | `git reset --soft HEAD~1` | Moving the branch pointer while retaining staged changes |
| Stash | `git stash`, `git stash pop` | Temporarily saving and restoring local changes |
| Remote tracking | `git fetch` | Updating remote-tracking references without integrating changes |
| Recovery | `git reflog` | Inspecting recent local reference movements |

Start with branching, merge and rebase in the simulator. Some commands in this table require a real local repository; the simulators support only subsets of Git.

**Interview check:** Why avoid rebasing commits that other people already depend on? Rewriting published history can disrupt collaborators. Compare merge and rebase using a diverged commit graph before moving on.
