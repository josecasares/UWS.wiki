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
Now, we only have to **deploy** the engine (it does some important things, as starting the communication), and to launch the **web server**. The webserver needs two ports; the first one is for the browser, and tipically is the port 80.
```python
ensemble.deploy()

UWServer(ensemble,8080,8081)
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
One aesthetically good option is using a image as a background, and inserting a title. So, inside the _body_ tag, we can include:
```html
<div class="fondo"><img src="deposito.png"/></div>
<div>
<div class="title">Level control with UWS</div>
```
Each referente to a tag is made trough the attribute _data-dir_. Every time UWS sees _data-dir_, it transform the tag in a dynamic content. For example, the level can be shown this way:
```html
<div class="content" style="left:350px;top:320px">
   Level:<span data-dir="level">0</span>%
</div>
```
Notice we have used a _span_ tag, not editable. If the value is writable, as a setpoint, the correct tag is an _input_:
```html
<div class="content" style="left:350px;top:355px">
   Setpoint:<input type="text" data-dir="level_setpoint"/>%
</div>
```
If you want to simply show or hide an element, use a _div_:
```html
<div class="content" style="left:950px;top:500px" data-dir="valvule_opened">OPENED</div>
<div class="content" style="left:950px;top:530px" data-dir="valvule_closed">CLOSED</div>
```
And if you require a digital command, your tag is a _checkbox_:
```html
<div class="content" style="left:1050px;top:500px">
   <input type="checkbox" data-dir="valvula_abrir"/>OPEN
</div>
<div class="content" style="left:1050px;top:530px">
   <input type="checkbox" data-dir="valvula_cerrar"/>CLOSE
</div>
```
Now you can open your browser, type _http://localhost_, and you should see your SCADA.
![UWS](http://josecasares.com/wp-content/uploads/deposito-con-uws.png)