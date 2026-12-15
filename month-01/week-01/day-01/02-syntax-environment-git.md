# Day 1 — Syntax, environments and Git

## 1. Indentation, comments, identifiers and keywords
Objective: understand how Python recognizes blocks and names. Indentation is syntax, not decoration. Use four spaces per level as recommended by PEP 8 (Python's style guide); exactly four spaces is a convention, not a language requirement. Mixing tabs and spaces can cause TabError. A comment is explanatory text ignored during execution; it begins with # outside strings.

### What is an identifier?
An identifier is a name used to refer to something in a program, such as a variable (a name bound to a value), function, class or module. In `age = 30`, `age` is the identifier. In `token_count = 100`, `token_count` is the identifier.

### What is a keyword?
A keyword is a word with special grammatical meaning in Python, such as `if`, `else`, `for` or `class`. Reserved keywords cannot be used as ordinary identifiers.

### Identifier rules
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
Expected: 100, True, True on separate lines.
Exercise: remove the indentation and explain IndentationError. Try naming a variable class.
Interview: Why does Python require indentation? It uses indentation to delimit suites rather than braces. Are soft keywords always reserved? No, their meaning depends on grammatical context.
[Reference](https://docs.python.org/3/reference/lexical_analysis.html)

## 2. Input and output
Objective: distinguish text input, numeric conversion and output formatting. input returns a string; print writes textual representations to a stream.

```python
tokens = int(input("Tokens: "))
print(f"Estimated cost: {tokens * 0.002:.2f}")
```
Input 1000 produces Estimated cost: 2.00 (hypothetical rate).
Exercise: enter abc; observe ValueError. Add validation after studying exceptions.
Interview: Why does input("...") + 1 fail? A string and integer cannot be added directly. Why use logging instead of print in production? Logging supports severity, handlers and structured operational context.
[Reference](https://docs.python.org/3/library/functions.html)

## 3. Imports
Objective: understand how Python organizes reusable code, keeps names separate, and loads code from other modules.

### What is a module?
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

### What is a namespace?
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

### What is import-time execution?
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
Expected output:
```text
Module loaded
Before function call
Hello
```
The top-level print executes on the first import; the second import normally uses the cached module. The function body runs only when greet is called.

### Combined example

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

### Importing a specific function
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
Exercise: add print("loaded") to helper.py and import helper twice in a fresh script. Observe one initial message.
Interview: What causes circular import failures? Modules may access names in partially initialized modules. Avoid cyclic dependencies and unnecessary import-time work.
[Reference](https://docs.python.org/3/tutorial/modules.html)

## 4. Virtual environments and pip
Objective: isolate project dependencies and ensure pip targets the intended interpreter.

### Why do we need a virtual environment?
A library is reusable code. A package is a distributable unit of software that can be installed. A dependency is software that your project needs to work. NumPy, for example, is a library for numerical computation.

Imagine two AI projects on the same computer:
- Project A requires NumPy 1.26.4.
- Project B requires NumPy 2.2.6.

Installing both versions into the same environment can cause conflicts. A virtual environment gives each project its own installed packages and Python executable (often linked to an existing installation). It does not require installing Python from scratch and is not an operating-system security sandbox.

### What is pip?
pip is Python's package installer. It downloads and installs packages and their required dependencies, typically from the Python Package Index (PyPI), an online package repository.

A virtual environment determines which project environment is used; pip installs packages into the environment associated with the interpreter used to run it. Activation changes the terminal's PATH so that the virtual environment's Python is selected by default. Activation is convenient but not mandatory.

### Understanding the commands
#### Breaking down `python -m venv .venv`

| Part | Meaning |
| --- | --- |
| `python` | Starts the Python interpreter. |
| `-m` | Tells Python to execute a module as a program. |
| `venv` | The standard-library module that creates virtual environments. |
| `.venv` | The destination directory where the environment is created. |

The first venv is a module name; the second, .venv, is a directory name. You can choose another name, for example `python -m venv myenv`. The name .venv is a common convention.

The command creates a directory containing a Python executable (which may be a link to an existing installation), configuration files, a location for installed packages and activation scripts.

**Creating is not activating.** This command creates the environment but does not change which interpreter your terminal uses. Activation is a separate step using the platform-specific commands in the next setup section.

#### Other commands
- `python -m pip install numpy`: runs pip using the selected interpreter and installs NumPy.
- `python -m pip freeze`: lists installed distributions in a format commonly used to record dependency versions.
- `deactivate`: restores the terminal's previous PATH after activation.

In AI engineering, isolation matters because libraries such as PyTorch, TensorFlow, NumPy and Transformers may have different compatibility requirements. Virtual environments isolate packages, but do not automatically resolve incompatible requirements within one project.

### First-time setup (create once)

Open a terminal in your project directory. The relative path .venv creates the environment inside the current directory. Multiple projects can share an environment, but separate environments are recommended to avoid dependency conflicts.

```bash
python -m venv .venv
```

### Activate the environment (each new terminal session)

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

### Verify and install packages

After activation, on either platform:
```bash
python -m pip --version
python -c "import sys; print(sys.executable)"
python -m pip install numpy
python -m pip freeze
```
The first two commands verify pip and interpreter paths; they do not activate anything. Expected: both paths refer to .venv.

### Reuse the existing environment tomorrow

Closing the terminal or shutting down the laptop does not delete .venv or its installed packages. Activation is session-specific.

1. Open a new terminal and navigate to the same project directory.
2. Activate the existing environment using the Windows or macOS/Linux command above.
3. Verify with python -m pip --version if needed.
4. Run your Python program. Do not recreate the environment or reinstall packages unless necessary.

Run `deactivate` when finished to restore the previous PATH. This does not delete packages or the environment. An editor may activate the selected environment automatically.

### Example: two projects with different dependencies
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
Expected: Project A reports version 1.26.4 and Project B reports 2.2.6. The double equals pins an exact package version. These installation examples require internet access and compatible packages; they have not been independently executed.

Exercise: create a second environment and compare interpreter paths. Never commit .venv.
Interview: Why python -m pip? It selects pip using the chosen Python interpreter. Is venv a security sandbox? No; it isolates Python dependencies, not OS permissions.
[Reference](https://docs.python.org/3/tutorial/venv.html)

## 5. Git and gitignore
Objective: distinguish working tree, staging area, local history and remote. A commit records staged changes; push transfers commits to a remote.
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
Expected: a new local commit, with no staged changes afterward if no other files changed.
Exercise: modify main.py and compare git diff with git diff --cached before and after staging.
Interview: Does gitignore remove tracked secrets? No. Remove tracked files appropriately and rotate exposed credentials; history may still contain them. What is the difference between commit and push? Local snapshot versus transferring commits to a remote.
[Git reference](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)

## Completion assessment
- [ ] Explain indentation and keywords.
- [ ] Build a CLI accepting numeric input.
- [ ] Import a reusable function.
- [ ] Demonstrate an isolated environment.
- [ ] Inspect staged changes and commit without secrets.

Examples are illustrative and have not been independently executed. Interview questions are representative, not verified company-specific questions.
