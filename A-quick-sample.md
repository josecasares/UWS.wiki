A project in UWS is composed by two elements: the engine and the interface. The main function of the engine is communicate (with controllers, databases, interfaces, etc.). The interface is the graphical representation of data towards the humans.
In this sample we will build a SCADA that communicates with a controller via Modbus TCP.
### Programming the engine
The engine code is built in Python. The first thing we have to do is importing the UWS code:
```python
from UWServerModule import *
```