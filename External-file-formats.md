File Name and Example Name Format | Current Location Example | Detailed Description | Notes
--- | --- | --- | --- 
Sensor Backup<br>&lt;deviceID&gt;_&lt;alpha&gt;.csv|&lt;HomeDir&gt;/CSVfiles|Contains backup of data as read from sensors and has been sent to broker.|Preferably the same information read from the sensor, with no or minimal manipulation.|The alpha character 
Longterm Backup<br> &lt;deviceID&gt;_&lt;digit&gt;.csv|&lt;HomeDir&gt;/CSVfiles|Contains backup of data as read from the broker. The digit is the Cayenne channel number with which the data was received.|This should be the same as the Sensor Backup.
Configuration File<br>cayenneMQTT.txt|&lt;HomeDir&gt;|[Toml](https://github.com/toml-lang/toml) file for storing configuration information for IOT Python files, such as the Broker username, password, and clientID|Only used for Broker (Cayenne) info initially.  Could be used to hold much more info.
| <br id=geofile >GPS info file</br>  RSSILatLong.csv | &lt;HomeDir&gt;CayMQTT | Data retrieved from a GPS sensor.<br>These values are in the format `<Minutes>:<Seconds including fractions>`.<p> <p>Fields are shown in the next column|Timestamp<br>,RSSI<br>Latitude whole number part<br>Complete Latitude<br>Longitude whole number<br>Complete Longitude

Note that there is more data about content and use of these file elsewhere in this Wiki, such as the [CayenneMQTT page](https://github.com/SteveCossy/IOT/wiki/CayenneMQTT).

