UWS runs on [Python 3]https://www.python.org/downloads/. Specifically, it has been developed and tested in version 3.5.1 32bits. It lets you use UWS on many platforms (Windows, UNIX/Linux, Mac OS X...). Please, follow the instructions in Python web page to install it in your system.
Additionally, UWS requires some modules for particular purposes: SQLAlchemy, pymodbus3, FreeOpcUa, Autobahn. Probably, you can get rid of some of them depending on your project. You can install them by the common way in Python:
'''
pip install SQLAlchemy
pip install pymodbus3
...
'''
Or alternativelly you can use setup.py:
