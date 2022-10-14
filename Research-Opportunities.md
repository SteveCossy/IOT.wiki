This is a living document.  It will change over time.  To follow updates, please log in to GitHub and ['Watch' this repository (menu across the top)](https://raw.githubusercontent.com/SteveCossy/IOT/master/documentation/GitHubWatchMenu.png).  You can also click 'revisions' just below the page header to see what has been changed.

## SteveCossy/IOT Repository History
The [Home Page](https://github.com/SteveCossy/IOT/wiki#internet-of-things-projects) of this Repository Wiki lists and briefly explains the various components that have been built into a type of IoT infrastructure.  Other Wiki pages describe details of projects that have been developed over about five years.  The initial inspiration and on-going application of this GitHub Repository is to [observe and enhance the breeding of penguins](https://github.com/SteveCossy/IOT/wiki/2020-21-season-Penguin-Data) off the coast of Taranaki.
## Examples of Student Projects
* Five Minute Bird Count (5MBC) analysis undergraduate Capstone Project from the 2021/22 summer. This project is not directly related to IoT, but does have an [excellent example of a dashboard](https://rpubs.com/Dagula/878124) giving a useful view of a range of statistics. More details are on this [Whitireia and WelTec web site](https://capstone.whitireiaweltec.ac.nz/details-5mbcdata.html).
* Informal [Node Red](https://nodered.org/) Research was undertaken by a Masters student.
* [Utilising Bluetooth Low Energy Beacon Technology To Improve Location-Based Information Sharing Processes In Higher Education Institutions](https://capstone.whitireiaweltec.ac.nz/details-postgrad2.html) - 90 Credit thesis for Master of Information Technology.
* Five Minute Bird Count (5MBC) analysis undergraduate Capstone Project from the 2021/22 summer. This project is not directly related to IoT, but does have an [excellent example of a dashboard](https://rpubs.com/Dagula/878124) giving a useful view of a range of statistics. More details are on this [Whitireia and WelTec web site](https://capstone.whitireiaweltec.ac.nz/details-5mbcdata.html).
* [Enhancements to implementation of this Repository](https://capstone.whitireiaweltec.ac.nz/details-iotmonitoring.html).
* [Documentation enhancements](https://capstone.whitireiaweltec.ac.nz/details-iot.html). The key document from this project is available [here](https://github.com/SteveCossy/IOT/blob/master/documentation/IoTprojectDocumentation2020Dec02.pdf).
* [Enhancements to implementation of this Repository](https://capstone.whitireiaweltec.ac.nz/details-iotmonitoring.html).
* A 2018 Capstone Project created a Proof of Concept for [Getting Environmental data from an API](https://dash-steve.herokuapp.com/) Enter a date to see recent rainfall at Zealandia and Makara.  Data is gathered using [APIs supplied by Greater Wellington](https://www.hbrc.govt.nz/assets/Document-Library/Council-Data/20170426-HilltopServerTrimmed.pdf) (and [here](http://wateruse.ecan.govt.nz/RiverRecorderQcEcanDaily.hts) ).  [Here is the public 'face' of this data.](http://graphs.gw.govt.nz/), and some API examples: [GW Sites](https://hilltop.gw.govt.nz/data.hts?Service=Hilltop&Request=CollectionList) and [measurements they provide](
http://hilltop.gw.govt.nz/data.hts?Service=Hilltop&Request=MeasurementList).


## [Published outputs related to this Repository](https://github.com/SteveCossy/IOT/wiki#relevant-publications)
## Project ideas
It is hoped that students will continue to want to work on this project.  Each student team can use and enhance the work that has gone on before.  These are predominantly undergraduate Capstone Projects, however, there is also scope for post-graduate projects.
### Current Technologies
Resources currently being used by this project include:
* [PICAXE](https://picaxe.com/) Educational processor, also used for long-term projects, as described by Andrew Hornblow in [this presentation](http://tinyurl.com/WandW2020).  PICAXE processors run their own version of the BASIC programming language which has striking similarity to use of low-level [Machine Code](https://www.techtarget.com/whatis/definition/machine-code-machine-language).
* [MQTT Protocol](https://mqtt.org/) which is very widely used to send data in the form of messages between IoT components.  Note that MQTT relies on having an [MQTT Broker](https://www.catchpoint.com/network-admin-guide/mqtt-broker).  Examples used in this Repository include [Mosquitto](https://mosquitto.org/) and [Cayenne](https://developers.mydevices.com/cayenne/features/).
* [Raspberry Pi](https://www.raspberrypi.org/) or similar computers for a variety of applications.
* Various other pieces of hardware comprising sensors, radio transmission devices and random supportive electronics largely developed by Andrew Hornblow.
* Python language, as used in this GitHub repository.
* [Cayenne](https://developers.mydevices.com/cayenne/features/) provides excellent **real-time** [visualisation of data](https://cayenne.mydevices.com/shared/622c6b9459344369225658c2/project/4e37debb-5ca4-4902-a4b5-c129e45dbf39) and an [MQTT Broker](https://www.catchpoint.com/network-admin-guide/mqtt-broker). 
* A [Mosquitto Broker](https://mosquitto.org/) have been used in previous projects and could be developed again.
### [Node-RED](https://nodered.org/) Development
This environment could be used to enhance the [Cayenne](https://developers.mydevices.com/cayenne/features/) immediate visualisation.  Node-RED could be used with some sort of simple database for longer-term output and further processing of the data.  Details of requirements could be negotiated with a Project Supervisor or Advisor, and client.
<br>This project would include research and applied work to deploy Node RED on a number of hardware platforms, including 
* Cloud hosted
* Raspberry Pi
* Linux Server
### [Arduino](https://www.arduino.cc/en/software) Development
Implementation of the IoT Infrastructure in this Project using an Arduino environment.  Arduino is the most widely used IoT environment, with or without [Arduino branded hardware](https://www.arduino.cc/en/hardware).  Code is written using ['Arduino C'](https://gist.github.com/baalexander/8530398).
<br>It is envisaged that this or Python development would use [Microsoft Visual Studio community edition](https://visualstudio.microsoft.com/vs/community/).  This option might include hardware and software support from [Econode](https://www.econode.nz/).
### Further Python Development
The [Wiki Home Page](https://github.com/SteveCossy/IOT/wiki#internet-of-things-projects) lists some enhancements that could be made to the existing infrastructure.  One option is further streamlining the process of writing the current version of the code to a 'new' Raspberry Pi.
### Wireless Field Work
Recently (April 2022) the author installed a [TTN](https://www.thethingsnetwork.org/) IoT gateway at a very prominent location in Wellington.  Work is required to document the coverage of this gateway within Zealandia and with wider city (it can be picked up from Petone and Eastbourne).
<br>This project could be combined with developing tools to display the results of a site survey.
### Server Development
There are options for further refinement of gateway and server devices used in the project. For example, [this interactive dashboard](http://students.pcsupport.ac.nz/OSM/?RSSILatLong.geojson.ZealandiaDec2019) is currently running on a Whitireia School of IT server.  Cayenne have a dashboard 'widget' [that can do this with the same data](https://photos.google.com/share/AF1QipMpx5H7yhAO3pz7FqHvqbKqyKwkwmFPvCHkLkwgWxWQaRkbGtYdeV327odDXFHeKQ/photo/AF1QipO9eoag0xfi3TA4FEZ3-wbshejjLXXLZ2BvuXwI?key=ZTdaOElmVWJuZjA4Mk5vR0dQQVg0Y2lXT050czBR)!  There is a lot of potential to enhance the functionality and ease of use of this server.
<br>An option here might be to write a gateway that receives serial communication and formats it into a structure that can be sent over [TTN](https://www.thethingsnetwork.org/).  This could tie together '[University of Shed](https://magstore.nz/products/the-shed-84-may-june-2019#:~:text=he%20calls%20the-,University%20of%20shed,-where%20school%20children)' low-cost electronics with the robustness of TTN.
### [PICAXE](https://picaxe.com/) Development
For those who are very keen to learn very low-level details of IoT, there is the option of developing and extending the sensors build by Andrew.  There are some examples of [PICAXE BASIC code](https://github.com/SteveCossy/IOT/tree/master/PicAxe) in this repository.

Most options for a Capstone Project involve software.  Examples could be:

Use a structure you have to learned in your degree to map out the existing code, showing interrelationships between the various software components and listing the inputs, function, and output of each function in the system.  Having completed that, you could define a set of target functions to be rewritten to be more efficient and implement your proposed changes. 
There are two parts of the project which deal with visualization.
CayenneMQTT and WebPy use a combination of Web libraries for Python and Javascript to implement the [GPS plotting](http://students.pcsupport.ac.nz/OSM/?RSSILatLong.geojson.ZealandiaDec2019) system.  This system has some interesting features, but is very rudimentary.  A Capstone Project could document the existing code, define extra functionality that could be added, then redevelop the system, including a specified set of additional features.
The [Visualisation](https://github.com/SteveCossy/IOT/tree/master/visualisation) project was a previous proof of concept Capstone Project, which implements a [hosted graphing page](https://dash-steve.herokuapp.com/).  This could be re-written to be hosted locally, with far more data storage, manipulation, and visualisation options.
A Networking project using this IoT infrastructure could focus on the Radio Frequency (RF) components.


Plan, document and execute an analysis of the functions of the LoRa modules.  These are highly configurable. Your project could set up a LoRa gateway connected to the Internet and establish a baseline for RF signal reach, using default parameters and tested with a [Software Defined Radio dongle](http://osmocom.org/projects/rtl-sdr/wiki), using [this software](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/).  The LoRa modules can also be configured to provide low speed Ethernet communication.
There are a number of factors that can be changed in this setup:

RF configurations settings could be changed, and the signal reach tested for each variation.
The antennae can be changed.
Testing can be repeated in a different physical environment.
Currently the School of Computing has access to LoRa modules using 433 MHz.  If different frequency modules can be obtained, then these could be compared.
A comparison could be made with 2.4 GHz (wifi) communication.

