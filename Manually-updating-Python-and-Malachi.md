Normally Malachi can be automatically updated from within the app.  However there may be occasions when Python needs to be updated in addition to Malachi - you will be informed by the app if this is the case.  Open and follow the appropriate set of instructions below based on your operating system.

> [!NOTE]
> During this guide there will be several commands that need to be run in a terminal window.
>
> To quickly copy a command, click on the copy icon that appears on the right hand side of the code block.  Then paste it into the terminal window using <kbd>Command &#8984;</kbd>+<kbd>V</kbd> and press <kbd>Enter</kbd> to run it.

## Windows

## Mac
* Close the Malachi app and server after taking a note of the new Python version that Malachi needs to be installed.
* Press <kbd>Command &#8984;</kbd>+<kbd>Space</kbd> to bring up the Spotlight search window.  Type <code>terminal</code> and press <kbd>Enter</kbd> to open a terminal window.
* Run each of the commands below in order in the terminal window, replacing `PYTHON_VERSION` with the new version of Python mentioned in the Malachi App.  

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

* Restart Malachi as normal.
## Linux / Raspbian