## Cicadacom Structure
Based largely on https://github.com/SteveCossy/IOT/blob/master/CayenneMQTT/Cicadacom%20LoRaRssi%201910.bas
<table>
<tr><td colspan = "7">7 Bytes over whatever radio system between two ASK or LoRa radio etc</td><tr>
<tr>
<td>Synch Header</td><td>Node ID</td><td>PicAxe Channel</td><td>Low byte of Data word</td><td>High byte of Data word</td><td>Checksum</td>
</tr><tr>
<td>':0' (2 bytes) synchronises serial input to start of data packet from background noise etc</td><td>Single numeric ASCII digit 1 ~ 9 identifies what local Node (generally Pi ) or other 'main system' www connected device</td><td>Single Capital A ~ Z identifies what channel is being used - see table below</td><td>Data low byte full 8 bit binary 0 ~ 255</td><td>Data high byte full 8 bit binary 0 ~ 255</td><td>XOR single byte made up of  = Node_ID XOR Channel_ID XOR L_Data XOR H_Data</td><td>
</tr>
</table>
Rx End Error Detection:
At the RF Rx end these same data are XOR'd with the CS byte and the result will be ZERO = 0 binary IF no individual bits have been corrupted.<br>
The H data byte + L Data byte make up a 16 bit word.
<h2> Cicadacom Data Representation </h2>
Note - this is implemented in the <a href=https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/MQTTUtils.py> MQTTUtils </a> library.
<table>
<tr>
<td>Data Type</td><td>DO / DI</td><td>Units</td><td>Data Structure</td><td>PicAxe Channel</td><td>Cayenne Channel</td><td>Notes (<a href=https://github.com/SteveCossy/IOT/blob/master/CayenneMQTT/Serial_to_MQTT.py>mainly from an example of Serial_to_MQTT</a>)</div></td>
</tr><tr>
<td>Logitude-Deg</td><td>Analog Input</td><td>Degrees Whole</td><td>Int</td><td>G</td><td>7</td><td>Divide by '1*-1' (We are always in Southern Hemisphere!) Max&nbsp;256</td>
</tr><tr>
<td>Logitude-dec</td><td>Analog Input</td><td>Degrees Decimal</td><td>Word</td><td>H</td><td>8</td><td>Divide by 60000 (convert betweens seconds and decimals of a degree) Max&nbsp;65335</td>
</tr><tr>
<td>Longitude-Deg</td><td>Analog Input</td><td>Degrees Whole</td><td>Int</td><td>I</td><td>9</td><td>Divide by 1 Max&nbsp;256</td>
</tr><tr>
<td>Longitude-dec</td><td>Analog Input</td><td>Degrees Decimal</td><td>Int</td><td>J</td><td>10</td><td>Divide by 60000 Max&nbsp;65335</td>
</tr><tr>
<td>Data</td><td>Analog Input</td><td>Varies</td><td>Varies</td><td>K</td><td>11</td><td>Variable of interest <br> eg&nbsp;RSSI Divide by 256 Max&nbsp;65335</td>
<tr>
<td>Battery</td><td>Analog Input</td><td>millVolts</td><td>Word</td><td>L</td><td>12</td><td>Divide by 1 Max&nbsp;65335</td>
</tr>
<tr>
<td>Button & Switch</td><td>Digital Output</td><td>Binary</td><td>byte</td><td>M</td><td>13</td><td>Divide by 1 Max&nbsp;500</td>
</tr>
<tr>
<td>Slider</td><td>Analog Output</td><td>percent</td><td>byte</td><td>N</td><td>14</td><td>Divide by 1 Max&nbsp;500</td>
</tr>
<tr>
<td>GPS Location</td><td>DI</td><td>Lat Lon Altitude [List]</td><td>gps 'm'</td><td>O</td><td>15</td><td>Needs to be past as a list.  Proprocess each part as per Channels G,H,I,J above.</td>
</tr>
<tr>
<td>RSSI</td><td>DI</td><td>float</td><td>Byte</td><td>V</td><td>22</td><td>Read from receiving LoRa 1268 module</td>
</tr>
<tr>
<td> </td><td> </td><td></td><td></td><td></td><td></td><td></td>
</tr>
<tr>
<td>Errors</td><td>DI</td><td></td><td>Byte</td><td>Err</td><td>40</td><td>Error reported from LoRa receiver.</td>
</tr>
</table>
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