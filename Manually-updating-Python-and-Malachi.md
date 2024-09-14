Normally Malachi can be automatically updated from within the app.  However there may be occasions when Python needs to be updated in addition to Malachi - you will be informed by the app if this is the case.  Open and follow the appropriate set of instructions below based on your operating system.

> [!NOTE]
> During this guide there will be several commands that need to be run in a terminal window.
>
> To quickly copy a command, click on the copy icon that appears on the right hand side of the code block.  You can then paste it into the terminal window and press <kbd>Enter</kbd> to run it.

## Windows
<details><summary><i>Show details</i></summary>
<br>

* Close Malachi completely, after taking a note of the new Python version that Malachi needs to be installed (e.g. `3.12.5`).
* Use File Explorer to find the folder where Malachi is installed.  Holding the `Shift` key, right click on this folder and choose `Open PowerShell window here` from the context menu that appears.
* Run the following command to allow PowerShell to run scripts, but only for the current session.  When prompted, type `Y` and press <kbd>Enter</kbd>.

```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

* Run each of the commands below in order in PowerShell, replacing `PYTHON_VERSION` with the new version of Python that was mentioned in the Malachi App (you can [check the version number here](https://raw.githubusercontent.com/crossroadchurch/malachi/master/src/python-required.txt)).

```pwsh
pyenv install PYTHON_VERSION
```

```pwsh
pyenv local PYTHON_VERSION
```

```pwsh
python -m pip install -r https://raw.githubusercontent.com/crossroadchurch/malachi/master/requirements.txt
```

```pwsh
copy src/UpdateMalachi.py .; python UpdateMalachi.py
```

* Close PowerShell and then restart Malachi as normal.

</details>

## Mac
<details><summary><i>Show details</i></summary>
<br>

* Close the Malachi app and server, after taking a note of the new Python version that Malachi needs to be installed (e.g. `3.12.5`).
* Press <kbd>Command &#8984;</kbd>+<kbd>Space</kbd> to bring up the Spotlight search window.  Type <code>terminal</code> and press <kbd>Enter</kbd> to open a terminal window.
* Run each of the commands below in order in the terminal window, replacing `PYTHON_VERSION` with the new version of Python that was mentioned in the Malachi App (you can [check the version number here](https://raw.githubusercontent.com/crossroadchurch/malachi/master/src/python-required.txt)).  

```
pyenv install PYTHON_VERSION
```

```
cd ~/Malachi && pyenv local PYTHON_VERSION
```

```
python -m pip install -r https://raw.githubusercontent.com/crossroadchurch/malachi/master/mac_requirements.txt
```

```
cp ~/Malachi/src/UpdateMalachi.py ~/Malachi && python ~/Malachi/UpdateMalachi.py
```

* Close the terminal and then restart Malachi as normal.

</details>

## Linux
<details><summary><i>Show details</i></summary>
<br>

* Close the Malachi app and server, after taking a note of the new Python version that Malachi needs to be installed (e.g. `3.12.5`).
* Open a terminal and navigate to the directory where Malachi is installed.
* Run each of the commands below in order in the terminal window, replacing `PYTHON_VERSION` with the new version of Python that was mentioned in the Malachi App (you can [check the version number here](https://raw.githubusercontent.com/crossroadchurch/malachi/master/src/python-required.txt)).  

```
pyenv install PYTHON_VERSION
```

```
pyenv local PYTHON_VERSION
```

```
sudo python -m pip install -r https://raw.githubusercontent.com/crossroadchurch/malachi/master/linux_requirements.txt
```

```
cp src/UpdateMalachi.py . && python UpdateMalachi.py
```

* Close the terminal and then restart Malachi as normal.

</details>

## Raspbian
<details><summary><i>Show details</i></summary>
<br>

* Close the Malachi app and server, after taking a note of the new Python version that Malachi needs to be installed (e.g. `3.12.5`).
* Open a terminal and navigate to the directory where Malachi is installed.
* Run each of the commands below in order in the terminal window, replacing `PYTHON_VERSION` with the new version of Python that was mentioned in the Malachi App (you can [check the version number here](https://raw.githubusercontent.com/crossroadchurch/malachi/master/src/python-required.txt)).  

```
pyenv install PYTHON_VERSION
```

```
pyenv local PYTHON_VERSION
```

```
python -m pip install -r https://raw.githubusercontent.com/crossroadchurch/malachi/master/pi_requirements.txt
```

```
cp src/UpdateMalachi.py . && python UpdateMalachi.py
```

* Close the terminal and then restart Malachi as normal.

</details>