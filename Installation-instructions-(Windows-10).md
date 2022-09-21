## Installing Python
* Download Python 3.8.10 from https://www.python.org/ftp/python/3.8.10/python-3.8.10-amd64.exe
* Run the Python installer that you downloaded.  On the first screen make sure that  `Add Python 3.8 to PATH` is selected before clicking `Install Now`.  If a User Account Control popup appears, allow the app to make changes to your device.

![install01](https://user-images.githubusercontent.com/13667773/191521126-51844798-924a-4d27-b534-698e593a6073.jpg)

* At the end of the installation process click on the option marked `Disable path length limit` and, on the User Account Control popup that appears, allow the app to make changes to your device.

![install02](https://user-images.githubusercontent.com/13667773/191519210-7ff2c169-5537-4b58-b893-ae1a3d09a159.jpg)

* Click on `Close` to complete the Python installation process.

![install03](https://user-images.githubusercontent.com/13667773/191519241-0c52a9db-2e85-4985-b95e-2df28886a9fc.jpg)


## Downloading Malachi
* Download Malachi from https://github.com/crossroadchurch/malachi/archive/refs/heads/master.zip and then extract the files from this zip archive.
* Open the extracted folder, which will be called `malachi-master`, and then move the folder contained within it (also called `malachi-master`) to an appropriate location on your computer.  You can also rename this folder to just `Malachi` if you'd like.

## Installing Malachi
* Open the Malachi folder and then run the program called `Install Malachi`.  If a Windows Defender SmartScreen appears, click on `More info` and then click on `Run anyway`.

![install04](https://user-images.githubusercontent.com/13667773/191519596-9240a435-e1b6-4870-98b8-baa96a635b7d.jpg)

![install05](https://user-images.githubusercontent.com/13667773/191519601-f624ee23-3ee7-4452-8ab9-35b7bc0b4c25.jpg)

* Once the installation process is complete press any key to close the installer.

## Running Malachi
* Open the Malachi folder and then run the program called `Start Malachi` to start the Malachi Server.  If a Windows Security Alert appears, allow Python to communicate on Private networks.

![install06](https://user-images.githubusercontent.com/13667773/191521151-5dd705d9-20b0-4f90-9ded-b88c2e600a97.jpg)

* You can now open the Malachi App in your browser (Malachi has been tested on Firefox and Chrome) by going to http://localhost:8000/app.  If you want to access the Malachi App from another computer on the same network, then replace `localhost` with the IP address of the computer running Malachi.

* To find out your computer's IP address, press the Windows key and "R" to open the Run dialog.  Then type `cmd` and press Enter to open the Command Prompt.  Type `ipconfig` and press Enter.  Your computer's IP address will be listed, and will probably be something like `192.168.1.3`

* There are a variety of different views of Malachi that you can open, either on the computer running Malachi or on another device on the same network.  The table below shows the address to visit for each view - simply replace `<SERVER>` with either `localhost` (if you're on the same computer as the Malachi Server) or the IP address of the computer running the Malachi Server.

| View | Address | Description |
| --- | --- | --- |
| App | `http://<SERVER>:8000/app` | Main app for setting up and running a service. |
| Musician View | `http://<SERVER>:8000/music` | Musician's view - displays chords and allows guitarists to specify capos. |
| Musician Control View | `http://<SERVER>:8000/music-control` | Extended musician's view, including buttons to control the service. |
| Screen | `http://<SERVER>:8000/screen` | Congregation view, to go on projector screen. |
| Singers View | `http://<SERVER>:8000/singers` | Singer's view, including "look ahead" to next slide of words. |

