# Day 1 · Topic 0 — Install Python and set up your workspace

Start here before running any examples. Python installation provides the interpreter; a virtual environment later isolates a project's dependencies. They are not the same thing.

## Install Python
Use CPython 3.12 or 3.13 as a conservative starting point for this course; later AI libraries may have their own version requirements.

- Windows: download Python from https://www.python.org/downloads/windows/. If the installer offers an option to add Python to PATH, enable it. PATH is the list of directories your operating system searches for executable commands.
- macOS: use the installer from https://www.python.org/downloads/macos/. Use python3 in Terminal.
- Ubuntu/Debian: open Terminal and run sudo apt update followed by sudo apt install python3 python3-venv python3-pip. Do not replace the operating system's Python.

## Verify installation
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

## Set up an editor
Install VS Code from https://code.visualstudio.com/ and the Microsoft Python extension from its Extensions panel. Create a folder called ai-engineering-practice, open it in VS Code, and select Python: Select Interpreter from the command palette. Choose the installed Python 3 interpreter.

Create hello.py with:
```python
print("Hello, Python!")
```
print is a built-in function that displays output. Save the file. Open the integrated terminal in VS Code and run python hello.py (or py hello.py / python3 hello.py). Expected output: Hello, Python!

## Next steps
Read [interpreter, scripts and REPL](01-interpreter-script-repl.md), then [syntax, environments and Git](02-syntax-environment-git.md). The latter explains how to create an isolated virtual environment and install packages using pip.

## Completion checklist
- [ ] Python 3 installed and version verified.
- [ ] Editor configured with the correct interpreter.
- [ ] hello.py executed successfully.

Commands are illustrative and have not been tested on each operating system. Installer screens and available versions may vary.
