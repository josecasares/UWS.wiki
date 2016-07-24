A project in UWS is composed by two elements: the engine and the interface. The main function of the engine is communicate (with controllers, databases, interfaces, etc.). The interface is the graphical representation of data towards the humans.
In this sample we will build a SCADA that communicates with a controller via Modbus TCP.
### Programming the engine
The engine code is built in Python. The first thing we have to do is importing the UWS code. After this, we must create an **ensemble** (a group of controllers, tags, alarms, trends, and all this stuf):
```python
from UWServerModule import *

ensemble=Ensemble()
```
The next step is define the **controller**, whose IP is for example _127.0.0.1_. Let's name it _plc1_.
```python
ensemble["plc1"]=MBPLC("127.0.0.1")
```
The fastest way to define **tags** is trough a CSV file. For example, create the file _vars1.csv_:
```csv
Name           ;PLC  ;Memory   ;Element ;Description
level          ;plc1 ;register ;0       ;Level
float_min      ;plc1 ;input    ;1       ;Minimum level
float_max      ;plc1 ;input    ;3       ;Maximum level
valve_opened   ;plc1 ;input    ;4       ;Valve is opened
valve_closed   ;plc1 ;input    ;5       ;Valve is closed
level_setpoint ;plc1 ;holding  ;2       ;Level setpoint
valve_open     ;plc1 ;coil     ;0       ;Open valve
valve_close    ;plc1 ;coil     ;1       ;Close valve
```
And import it into the ensemble:
```python
ensemble.import_tags("vars1.csv")
```
Now, we only have to **deploy** the engine (it does some important things, as starting the communication), and to launch the **web server**. The webserver needs two ports; the first one is for the browser, and tipically is port 80.
```python
ensemble.deploy()

UWServer(ensemble,80,8081)
```
### Programming the interface
The interface is defined in HTML. There are some files in Javascript and CSS that take care of the communication, representation and so on. You only must keep them and this structure in your html:
```html
<html>
<head>
<script src="uws/jquery.js"></script>
<script src="uws/j.js"></script>
</head>
<body>

</body>
</html>
```