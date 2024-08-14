# Windows 10

## Installing pyenv and updating Python

1. Use File Explorer to find the folder where Malachi is installed.  Holding the `Shift` key, right click on this folder and choose `Open PowerShell window here` from the context menu that appears.

2. Before installing pyenv we'll check what version of Python is currently installed on your system, if any.  Type the command below into PowerShell (you can copy it by clicking the icon at the right) and press `Enter` to run it.  Take a note of the Python version number that is displayed e.g. `3.8.10`
```pwsh
python --version
```

3. Next we'll allow PowerShell to run scripts, but only for the current session, by running the following command.  Click the icon at the right to copy it, then paste it into PowerShell and press `Enter`. You'll be prompted to confirm your decision, type `Y` and press `Enter`.
```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

4. Install pyenv by running the following command in PowerShell:
```pwsh
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/pyenv-win/pyenv-win/master/pyenv-win/install-pyenv-win.ps1" -OutFile "./install-pyenv-win.ps1"; &"./install-pyenv-win.ps1"
```

5. Run the command below in PowerShell to see what version of Python is being used on your system, according to pyenv. If it's the same as the version you noted earlier, you can skip the next step and carry on to step 7.
```pwsh
pyenv global
```

6. To re-establish the correct global version of Python (which might be used by other programs installed on your computer), run the two commands below one after another, replacing `VERSION` by the version number you noted in step 1 (e.g. `pyenv install 3.8.10`).  The first command may take some time to complete.
```pwsh
pyenv install VERSION
```
```pwsh
pyenv global VERSION
```

7. We can now install and set the version of Python that Malachi will use by running the commands below in PowerShell.
```pwsh
pyenv install 3.12.5
```
```pwsh
pyenv local 3.12.5
```