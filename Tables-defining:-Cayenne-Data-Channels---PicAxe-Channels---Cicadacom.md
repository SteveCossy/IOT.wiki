## Cicadacom Structure
Based largely on [https://github.com/SteveCossy/IOT/blob/master/PicAxe/Cicadacom LoRaRssi 1910.bas](https://github.com/SteveCossy/IOT/blob/master/PicAxe/Cicadacom%20LoRaRssi%201910.bas), but tends to vary with each sensor created.
([Tables created online from HTML.](https://jmalarcon.github.io/markdowntables/))
|7 Bytes   |over whatever radio system|between two ASK|or LoRa |radio etc||
|--- |--- |--- |--- |--- |--- |
|Synch Header|Node ID|PicAxe Channel|Low byte of Data word|High byte of Data word|Checksum|
|':0' (2 bytes) synchronises serial input to start of data packet from background noise etc|Single numeric ASCII digit 1 ~ 9 identifies what local Node (generally Pi ) or other 'main system' www connected device|Single Capital A ~ Z identifies what channel is being used - see table below|Data low byte full 8 bit binary 0 ~ 255|Data high byte full 8 bit binary 0 ~ 255|XOR single byte made up of  = Node_ID XOR Channel_ID XOR L_Data XOR H_Data|

Rx End Error Detection:
At the RF Rx end these same data are XOR'd with the CS byte and the result will be ZERO = 0 binary IF no individual bits have been corrupted.<br>
The H data byte + L Data byte make up a 16 bit word.
## Cicadacom Data Representation
Note - this is implemented in the [MQTTUtils](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/MQTTUtils.py) library.
|Data Type|DO / DI|Units|Data Structure|PicAxe Channel|||
|--- |--- |--- |--- |--- |--- |--- |
|Logitude-Deg|Analog Input|Degrees Whole|Int|G|7|Divide by '1*-1' (We are always in Southern Hemisphere!) Max 256|
|Logitude-dec|Analog Input|Degrees Decimal|Word|H|8|Divide by 60000 (convert betweens seconds and decimals of a degree) Max 65335|
|Longitude-Deg|Analog Input|Degrees Whole|Int|I|9|Divide by 1 Max 256|
|Longitude-dec|Analog Input|Degrees Decimal|Int|J|10|Divide by 60000 Max 65335|
|Data|Analog Input|Varies|Varies|K|11|Variable of interest  eg RSSI Divide by 256 Max 65335|
|Battery|Analog Input|millVolts|Word|L|12|Divide by 1 Max 65335|
|Button & Switch|Digital Output|Binary|byte|M|13|Divide by 1 Max 500|
|Slider|Analog Output|percent|byte|N|14|Divide by 1 Max 500|
|GPS Location|DI|Lat Lon Altitude [List]|gps 'm'|O|15|Needs to be past as a list.  Preprocess each part as per Channels G,H,I,J above.|
|RSSI|DI|float|Byte|V|22|Read from receiving LoRa 1268 module|
||||||||
|CPU Temp|DI||Byte|CPUtemp|41|Internal Pi value|
|Errors  |DI||Byte|Status|40|Status Report from Device|

The Cicadacom system is completely flexible about channel ID
This generally this aligns simple to ID field instruments and devices as Cicadacom A, B, C with Cayenne Channels 1,2,3 etc
All Cicadacom communication data handling within the field / picaxe is a word over the radio in any case
For the project whether a word or a byte resolution is needed is per use / test case

Lower alpha characters are for 'Sand Pit' testing day to day demo, ease of student simple projects that will come and go.

Channels W,X,Y,Z are generally reserved as system monitoring variables
W = local temperature... Is your house on fire etc  ( decimal degree C )
X = Local ambient light... Did you leave the lights on in the attic (wobbly relative number )
Y = QoS and is critical to know how good your radio link expressed as 100% over last hour LoRa will most likely pin to 100% all the time
Z = Voltage of the Picaxe / Cicadacom Pi supply voltage in mVolts

# 'Current' sensors:
Updated 2 August 2020
## Portable GPS Sensor
Channels 7,8,9,10,11,12 as listed above.
## Kihi-01
(1) Moisture
(2) Ambient Temp
(3) Seq Nbr
(4) Solar Batt Lvl
## Kihi-02
(19) Kihi-02 Moisture Level inside box (Rh%)
(20) Kihi-02 Temp inside box (Deg C)
(21) Kihi-02 Sequence Nbr for QOS check
(22) Kihi-02 Battery Voltage (mV)

## ZIP Gateway - internal values
(40) Status-Polybox-64e2ac
(41) CPU Temp
(43) Load Avg %
(44) Disk Used %
(45) Wifi Link Quality
(46) Wifi Level Quality
(47) Ext Temp





