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
Install VS Code from https://code.visualstudio.com/ and the Microsoft Python extension from its Extensions panel.

## Create your first Python project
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

Expected output: Hello, Python!

## Prepare two separate projects for the virtual environment exercise
Create two sibling folders using your file manager: project-a and project-b. Open each separately in VS Code and create a main.py file in each, using the same print example above. Save and run each file from its own project terminal.

```text
project-a/
    main.py
project-b/
    main.py
```

These are independent projects. Later, in [Topic 2](02-syntax-environment-git.md), you will create a separate virtual environment inside each folder, activate it, and install its own dependencies. Do not create the environments yet; the next lesson explains those commands in order.

- [ ] Editor configured with the correct interpreter.
- [ ] hello.py executed successfully.
- [ ] Both practice projects created and their main.py files executed from their respective directories.
