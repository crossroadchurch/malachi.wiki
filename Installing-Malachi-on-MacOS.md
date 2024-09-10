> [!NOTE]
> During this guide there will be several commands that need to be run in a terminal window.
>
> To quickly copy a command, click on the copy icon that appears on the right hand side of the code block.  Then paste it into the terminal window using <kbd>Command &#8984;</kbd>+<kbd>V</kbd> and press <kbd>Enter</kbd> to run it.

## Download and extract Malachi
* Press <kbd>Command &#8984;</kbd>+<kbd>Space</kbd> to bring up the Spotlight search window.  Type <code>terminal</code> and press <kbd>Enter</kbd> to open a terminal window.
* Run the following command which will install Malachi in your home directory (specifically, in `~/Malachi`):

```
curl -L -o malachi-master.zip https://github.com/crossroadchurch/malachi/archive/refs/heads/master.zip && unzip malachi-master.zip && mv ~/malachi-master ~/Malachi && rm malachi-master.zip
```

## Install Homebrew
* Run the command below in the terminal window.  You will be prompted for your password at the start and will then need to press <kbd>Enter</kbd> to start the installation.  It may take about 5 minutes for Homebrew to be installed and for you to be returned to an empty command prompt.

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Install pyenv
* Pyenv will help us to install a specific version of Python, and make it easy for us to change this version in the future if needed.
* Run each of the commands below in order in the terminal window.

```
brew update && brew install ncurses && brew install pyenv
```

```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc && echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc && echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```

```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zprofile && echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/. zprofile && echo 'eval "$(pyenv init -)"' >> ~/.zprofile
```

```
exec "$SHELL"
```

## Installing Python 3.12.5
* Run each of the commands below in order in the terminal window.  The first and last ones may take some time to complete.

```
pyenv install 3.12.5
```

```
cd ~/Malachi && pyenv local 3.12.5
```

```
python -m pip install -r https://raw.githubusercontent.com/crossroadchurch/malachi/master/mac_requirements.txt
```

## Desktop shortcut to Malachi
* Run each of the commands below in order in the terminal window.  This will setup a script called ```RunMalachi.sh``` on your desktop to start the Malachi server.

```
touch ~/Desktop/RunMalachi.sh
```

```
echo '#!/bin/sh' >> ~/Desktop/RunMalachi.sh && echo 'cd ~/Malachi' >> ~/Desktop/RunMalachi.sh && echo 'python Malachi.py' >> ~/Desktop/RunMalachi.sh
```

```
chmod 755 ~/Desktop/RunMalachi.sh
```

* You can now close the terminal window.

## Running Malachi
* Double click ```RunMalachi.sh``` on your desktop to start the Malachi server.
* Open your web browser of choice and go to ```localhost:8000/app``` to use the Malachi app.