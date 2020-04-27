## Scripts that get data from an MQTT broker (such as [Cayenne](https://developers.mydevices.com/cayenne/docs/intro/) or [Mosquitto](https://mosquitto.org/))<br> ... and into:
* backup csv files.
* on to a map if asked.

The essential files for this part of the project are in the [CayenneMQTT](https://github.com/SteveCossy/IOT/tree/master/CayenneMQTT) folder. This is an original folder and once contained all required scripts.  Some have been moved to the [LoRa Read](https://github.com/SteveCossy/IOT/wiki/LoRaReAd) page.

### First we need to generate a config file:
This needs to start with four keys:
<table ><tr><td>
Three Cayenne specific settings come from the Cayenne Project Configure settings
<ul><li>MQTT Username - Required to open this Project
<li>MQTT Password - Likewise - open Project
<li>Client ID - Required to access specific data once you have already opened the Project
<li>Unique Client ID - This is a standard MQTT requirement.  Each process that wants to open the project must have a unique Client ID.<br> The libraries provided by Cayenne don't have any obvious way to handle this.  Perhaps the ClientID used by the library is made up on the fly.  (Perhaps my software should do this ... hummm )  Otherwise only one process could open an MQTT source at a time.  In our case we need two - one to publish MQTT to Cayenne, second to subscribe to Cayenne to get the data back out.
</td><td >
<img src="https://raw.githubusercontent.com/SteveCossy/IOT/master/CayenneMQTT/CayenneProjectConfigure.png"  alt="Click the Gear icon on the project header, then select Configure"  width="300" > (Right-Click image and open in a new tab to view.)
</td></tr></table>

* MkAuthSettings.py <MQTT Password> <MQTT Password> <Client ID> <br>Create a config file, using the [TOML](https://pypi.org/project/toml/) library. <br>Currently this code puts the code into a static file - this needs thinking and fixing
* RdAuthSettings.py <br>Dumps the current configuration settings, to check you've created it properly
### Read our data from a sensor to Cayenne:
* This is covered in detail on the [LoRa Read](https://github.com/SteveCossy/IOT/wiki/LoRaReAd) page.
### Python code to get the information from Cayenne, into local files:
<ul><li>cayMQTT_to_csv.html <br>Uses generic [Paho-MQTT](https://pypi.org/project/paho-mqtt/) libraries to get information from Cayenne.  The generic libraries are used because this is a very simple operation so I want to retain control over it, without introducing the far more multi-purpose Cayenne specific libraries.  It is envisaged that at some stage a different MQTT broker might be used.
<ul><li> Reads MQTT data from Cayenne <li> Writes csv file</ul>
<li> csv2json-CayMQTT.py <br>Converts csv file into a geoJason format.  Creates Time variable, which should be done later.
<ul><li> Reads csv file <li> Writes geoJason file such as RSSILatLong.geojson <a href=http://students.pcsupport.ac.nz/OSM/?RSSILatLong.geojson.ZealandiaDec2019> which can then be used to place pins on a map like this</a>. </ul>
</ul>

Both these sets of scripts, and others, use various text file (TOML or csv) to store data externally.  These files are described [here](https://github.com/SteveCossy/IOT/wiki/External-file-formats).

### HTML and Javascript code to get the information from local files onto a webpage:

This code is a combination and client side and server side scripts.

<li><b> index.html</b> Contains HTML and Javascript to display the geoJson information nicely.
<ul><li> Reads geoJson file <li> Provides web page<li>Uses: style.css to be stylish</ul>
<li> Supporting files (subfolders and file required in **index.html** folder)
<ul><li> scripts <li> styles 
<li>
<b>favicon.ico</b> Icon that appears in the browser tab
</li>
</ul></ul></ul>

<h3>Other files</h3>
<ul>
<li> <b>CayenneProjectConfigure.png</b> Documentation used above and on another Wiki page.

<li> <b>README.rst</b> Readme file for this folder.
</ul>
<h4>Most of these ones will be removed...</h4>
<ul><li> Cicadacom LoRaRssi 1910.txt

<li> FixRandoms.sh
<li> GPS RF Tx Lat Lon JKL 1910.txt

<li> RSSILatLong.geojson

<li> RestartCSV.sh

<li> Serial_to_MQTT.py

<li> csv2json-CayMQTT-hm.py

<li>references.html - list of URLs used to build the above
<li>requirements.2019-11-25 - superset of libraries required to be imported using pip3 
<li>cayMQTT_to_csv.py - Old file, to be deleted at some point, after checking
</ul>