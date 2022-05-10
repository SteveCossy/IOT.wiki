# Internet of Things Project(s)

Most information about development of this project will be found in the the [Issues discussions](https://github.com/SteveCossy/IOT/issues?utf8=%E2%9C%93&q=is%3Aissue).  Overall information is in the [Operation](https://github.com/SteveCossy/IOT/wiki/Operation) wiki pages.
A broad summary of the context and some detailed documentation is available [here](https://github.com/SteveCossy/IOT/raw/master/documentation/IoTprojectDocumentation2020Dec02.pdf).

| Git Folder| Contents| Opportunities for research & development|
| -------------: |:-------------|:-----:|
| **Project Purpose**| This project creates a low-cost environment for sensors reading field data and making it available to stakeholders by some purpose appropriate method.<br>Initially focussed primarily on using a PicAxe processor to read sensors and transmit data over LoRa, which is received by another sensor attached to a Raspberry Pi. | <ul><li> Investigate influence on interference from power supply to the RF signal. <li> Map out code, showing interrelationships, and look at ways to tidy it up in general. <li> Currently only reports to [Cayenne's cloud](https://cayenne.mydevices.com/cayenne/login), which doesn't take txt strings.  Perhaps create our own [Mosquitto](https://mosquitto.org/) server. <li> More information could be put into the [toml](https://github.com/toml-lang/toml) configuration file.</ul>
| **[LoRaReAd](https://github.com/SteveCossy/IOT/wiki/LoRaReAd)**| Files created to get data direct from LoRa module to Pi|<ul><li> Make more general - code can recognise LoRa module model, and adapt.<li>Incoming data needs to be put into a queue to help with error recovery <li> Code should report current status of LoRa module into a txt file (at least) on startup. <li> LoRa parameters should be able to be changed in the field.</ul>
| **[CayenneMQTT](https://github.com/SteveCossy/IOT/wiki/CayenneMQTT)** & [**WebPy**](https://github.com/SteveCossy/IOT/tree/master/webpy) |	All files to get MQTT data from Cayenne in to a csv file, then to geojson (*CayenneMQTT*) and on to an OpenStreetMap page (*WebPy*). <p> This code uses Python and Javascript to [create web pages for visualization of GPS data](http://students.pcsupport.ac.nz/OSM/?RSSILatLong.geojson.ZealandiaDec2019) previously read in by the *LoRaReAd* project.|<ul><li> Currently very static.  Should be able to recognise data structure and create / read **.csv** data to match. <li> Change structure to put data into a database and provide visualization options etc (perhaps with [Plotly](https://plot.ly/))<li>[OpenStreetMap](https://www.openstreetmap.org/#map=19/-41.29298/174.75242&layers=NDG) section is written in Javascript for execution in a browser.  This could probably be enhanced with some time and thought.<li> Both the Python and Javascript code could offer greater functionality, in a more user-friendly format.</ul>|
| **PicAxe**|	BASIC code that going into the [PicAxe 08M2 processor](http://www.picaxe.com/Hardware/PICAXE-Chips/PICAXE-08M2-microcontroller/) used for most of our sensors and some gateways.|<ul><li> Could have Python code that can be given parameters, and will then generate BASIC and documentation. <li> USB serial port from a Pi could be used to upload different code to the PicAxe.</ul>|
| **Test**| Short Python scripts for test concepts and other generally useful standalone things.|
| **MQTTupload**|	Major accumulation of working files across these projects
| **OSM-PythonAndLeaflet**|	OpenStreetMap related stuff|
| **ZIP-v0.01**|	Old Stuff from Andrew|
| **documentation**|	Random Notes|
| **om2p**|	Notes for using OpenMesh access points|
| **readsensors**|	Initial notes on reading sensors from a Pi|
| [**Visualisation**](https://github.com/SteveCossy/IOT/tree/master/visualisation)|This project was a previous proof of concept Capstone Project, which implements a hosted graphing page.<p>[See the project README.mk file for more information](https://github.com/SteveCossy/IOT/tree/master/visualisation)|This could be re-written to be hosted locally, with far more data storage, manipulation, and visualisation options.|
# Relevant Publications
[More details on Google Scholar](https://scholar.google.co.nz/citations?view_op=list_works&hl=en&hl=en&user=1Vml8R8AAAAJ)
<br>S Cosgrove, M Way, A Way, A Hornblow (2021) [Power Supply Dynamics for Outdoor IoT](https://www.citrenz.ac.nz/conferences/2021/pdf/3.%20CITRENZ%202021%20Paper%20by%20%20Steve%20Cosgrove%20_%20Matthew%20Way_Ann%20Way_%20Andrew%20Hornblow.pdf)
<br>J Pillai (2019) **Measuring the Performance of IEEE 802.11n & ac Wireless Networks in a Complex Multipath Environment** <sub><sup>Unpublished thesis presented in partial fulfillment of the requirements for the degree of Master of Information Technology at Whitireia Polytechnic.</sup></sub>
<br>S Cosgrove, A Hornblow (2018) [Using Environmental Sensors with Mosquitto, Python, and other dangerous components](https://www.citrenz.ac.nz/conferences/2018/pdf/2018CITRENZ_Poster_81_Cosgrove_Sensors.pdf)
<br>C Thakur, S Cosgrove (2015) [Testing New Zealand Bush Environment Using Simulation
Tools](https://www.citrenz.ac.nz/conferences/2015/pdf/2015CITRENZ_3_Poster_Thakur_NZ_Bush_v3.pdf)
<br>J Pillai, S Cosgrove, D Strode (2014) [Development of an Optimal Wireless Network Solution to
Connect End-User Devices in a Bush Environment](https://www.citrenz.ac.nz/conferences/2014/pdf/2014ITx_23_CITRENZ_Poster_Pillai_WirelessNetwork.pdf)
<br>S Cosgrove, V Naik, R Johal (2013) [Wireless Network goes bush: Wifi in Zealandia](https://www.citrenz.ac.nz/conferences/2013/pdf/2013CITRENZ_3_Poster_Cosgrove_37_Wireless.pdf)
