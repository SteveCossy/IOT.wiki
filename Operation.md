I'm all ready for some serious testing! (25 January 2020)

Most information about development of this project will be found in the the [Issues discussions](https://github.com/SteveCossy/IOT/issues?utf8=%E2%9C%93&q=is%3Aissue).

Steps to make everything work are:
* Run an updated old bash script, [Run-If-Needed-ZIP.sh](https://github.com/SteveCossy/IOT/blob/master/MQTTupload/Run-If-Needed-ZIP.sh), that starts the Python code.  No need to have a cron job to start the script on reboot, because this script will catch a restart anyway.
* That script starts the main Python code, [LoRa_to_MQTT.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/LoRa_to_MQTT.py), which reads a LoRa module over serial, and sends output to an MQTT broker (currently Cayenne).
* LoRa_to_MQTT chugs away (that's a technical term) reading data and sending it to the cloud, as well as keeping a local copy in a local CSV file.  Location of the local files, and cloud being used is specified in variables near the start of [LoRa_to_MQTT.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/LoRa_to_MQTT.py).
* If there is an error in [LoRa_to_MQTT.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/LoRa_to_MQTT.py), three things happen:
* * Outputs the traceback into a file 'LOG_<script name>'
* * Writes an entry into a error CSV, containing the timestamp, device id, and script name
* * Sends a status flag to Cayenne, with a number less than 0 (currently -1)
* * Cayenne has a trigger set to email me if this happens.  As well as that, the Cayenne Status channel can give a useful reference showing when crashes have happened.
![Example of data report from Cayenne Status channel](https://user-images.githubusercontent.com/18506916/73105814-ca326f00-3f5e-11ea-8506-b6e547e6459f.png)

