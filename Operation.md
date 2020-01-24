I'm all ready for some serious testing! (25 January 2020)
I've updated an old bash script, [Open Run-If-Needed-ZIP.sh script](https://github.com/SteveCossy/IOT/blob/master/MQTTupload/Run-If-Needed-ZIP.sh), that starts the Python code.  No need to have a cron job to start the script on reboot, because this script will catch a restart anyway.
That script starts the main Python code, LoRa_to_MQTT.py, which reads a LoRa module over serial, and sends output to an MQTT broker (currently Cayenne).
