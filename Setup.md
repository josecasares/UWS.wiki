UWS runs on [Python 3](https://www.python.org/downloads/). Specifically, it has been developed and tested in version 3.5.1 32bits. It lets you use UWS on many platforms (Windows, UNIX/Linux, Mac OS X...). Please, follow the instructions in Python web page to install it in your system. That should be easy.

Additionally, UWS requires some modules for particular purposes: SQLAlchemy, pymodbus3, FreeOpcUa, Autobahn. Probably, you can get rid of some of them depending on your project. You can install them by the common way in Python:
```
pip install SQLAlchemy
pip install pymodbus3
...
```
Or alternativelly you can use _setup.py_ if you don't mind installing them all:
```
py setup.py install
```
That's all. Now you can build and test your SCADA.
### Notes about the web server
UWS raises up its own web server, so you don't have to worry about installing aditional software. However, you will need to reserve two TCP ports for:
* Web interface. That is the port for the HTTP files. Browser retrieve them through port 80, unless you explicitly ask for another one (_http://url:port/path_).
* SCADA communication. This port enables a websocket for a fast bidirectional asynchronous data communication. You can use anyone you prefer.

Obviously, these ports must be used exclusively by UWS. And they must be open if you work behind a firewall.