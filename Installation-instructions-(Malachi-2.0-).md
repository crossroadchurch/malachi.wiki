# Windows 10

## Installing pyenv and updating Python

Pyenv allows us to easily install multiple versions of Python on the same machine.

1. First check what version of Python is currently installed on your system, if any.  Open PowerShell by pressing `Win` + `X` and choosing Windows PowerShell from the list that appears.  Type the command below (you can copy it by clicking the icon at the right) and press `Enter` to run it.  Take a note of the Python version number that is displayed e.g. `3.8.10`
```pwsh
python --version
```

2. Next we'll allow PowerShell to run scripts, but only for the current session, by running the following command.  Click the icon at the right to copy it, then paste it into PowerShell and press `Enter`. You'll be prompted to confirm your decision, type `Y` and press `Enter`.
```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

3.   Install pyenv by running the following command in PowerShell:
```pwsh
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```