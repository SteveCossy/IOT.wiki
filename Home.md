# Internet of Things Project(s)

Most information about development of this project will be found in the the [Issues discussions](https://github.com/SteveCossy/IOT/issues?utf8=%E2%9C%93&q=is%3Aissue).  Overall information is in the [Operation](https://github.com/SteveCossy/IOT/wiki/Operation) wiki pages.

| Git Folder| Contents| Opportunities for research & development|
| -------------: |:-------------|:-----:|
| **Project Purpose**| This project creates a low-cost environment for sensors reading field data and making it available to stakeholders by some purpose appropriate method.<br>Initially focussed primarily on using a PicAxe processor to read sensors and transmit data over LoRa, which is received by another sensor attached to a Raspberry Pi. | <ul><li> Investigate influence on interference from power supply to the RF signal. <li> Map out code, showing interrelationships, and look at ways to tidy it up in general. <li> Currently only reports to [Cayenne's cloud](https://cayenne.mydevices.com/cayenne/login), which doesn't take txt strings.  Perhaps create our own [Mosquitto](https://mosquitto.org/) server. <li> More information could be put into the [toml](https://github.com/toml-lang/toml) configuration file.</ul>
| **[LoRaReAd](https://github.com/SteveCossy/IOT/wiki/LoRaReAd)**| Files created to get data direct from LoRa module to Pi|<ul><li> Make more general - code can recognise LoRa module model, and adapt.<li>Incoming data needs to be put into a queue to help with error recovery <li> Code should report current status of LoRa module into a txt file (at least) on startup. <li> LoRa parameters should be able to be changed in the field.</ul>
| **[CayenneMQTT](https://github.com/SteveCossy/IOT/wiki/CayenneMQTT)**|	All files to get MQTT data from Cayenne in to a csv file, then to geojson and on to an OpenStreetMap page |<ul><li> Currently very static.  Should be able to recognise data structure and create / read **.csv** data to match. <li> Change structure to put data into a database and provide visualization options etc (perhaps with [Plotly](https://plot.ly/))<li>[OpenStreetMap](https://www.openstreetmap.org/#map=19/-41.29298/174.75242&layers=NDG) section is written in Javascript for execution in a browser.  This could probably be enhanced with some time and thought.</ul>
| **PicAxe**|	BASIC code that going into the [PicAxe 08M2 processor](http://www.picaxe.com/Hardware/PICAXE-Chips/PICAXE-08M2-microcontroller/) used for most of our sensors and some gateways.|<ul><li> Could have Python code that can be given parameters, and will then generate BASIC and documentation. <li> USB serial port from a Pi could be used to upload different code to the PicAxe.</ul>| 
| **Test**| Short Python scripts for test concepts and other generally useful standalone things.|
| **MQTTupload**|	Major accumulation of working files across these projects
| **OSM-PythonAndLeaflet**|	OpenStreetMap related stuff|
| **ZIP-v0.01**|	Old Stuff from Andrew|
| **documentation**|	Random Notes|
| **om2p**|	Notes for using OpenMesh access points|
| **readsensors**|	Initial notes on reading sensors from a Pi|
| **visualisation**|	Notes from a Dash student Project|