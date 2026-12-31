# Installation Guide

[Skip to Android (Termux)](#android-termux)

## Windows, macOS, Linux

### Step 1

Install Python 3.9 or newer.

**Windows**

Install the Python Install Manager from [python.org](https://www.python.org/downloads/) or with WinGet:

```
winget install 9NQ7512CXL7T
```

Then open a new terminal and run:

```
py install default
```

Skip to Step 4. If `pip` reports `externally-managed-environment`, or `pymitool` isn't found after installing, follow Steps 2 and 3 too.

**macOS**

Download it from [python.org](https://www.python.org/downloads/) or use [Homebrew](https://brew.sh/):

```
brew install python
```

**Ubuntu/Debian**

```
sudo apt install python3 python3-venv
```

**Fedora**

```
sudo dnf install python3
```

**Arch Linux**

```
sudo pacman -S python
```

### Step 2

Create a virtual environment (any name works).

**Windows**

```
py -m venv anyname
```

If `py` isn't found, use `python -m venv anyname`.

**macOS/Linux**

```
python3 -m venv anyname
```

### Step 3

Activate the environment.

**Windows**

```
# PowerShell
anyname\Scripts\Activate.ps1

# CMD
anyname\Scripts\activate.bat
```

If PowerShell blocks the script, run this first:

```
Set-ExecutionPolicy -Scope Process RemoteSigned
```

**macOS/Linux**

Run `echo $SHELL` if you're not sure which shell you use.

```
# bash/zsh
source anyname/bin/activate

# fish
source anyname/bin/activate.fish

# tcsh
source anyname/bin/activate.csh
```

### Step 4

Install MiTool:

**Windows**

```
py -m pip install pymitool
```

**macOS/Linux**

```
pip install pymitool
```

Then run:

```
mitool
```

> [!NOTE]
> If you used a virtual environment, activate it again (Step 3) in every new terminal before running `mitool`.

---

## Android (Termux)

### Install Termux

Install it from [GitHub](https://github.com/termux/termux-app/releases/latest). On Termux (without root) you also need the [Termux:API](https://github.com/termux/termux-api/releases/latest) app installed.

### Quick Installation

```
curl -sS https://raw.githubusercontent.com/MiForge/MiTool/main/install.sh | bash
```

Or install manually:

### Step-by-step Installation

```
pkg update && pkg upgrade
pkg install python-pip
pip install pymitool
```

Then run:

```
mitool
```
