## Cicadacom Structure
Based largely on https://github.com/SteveCossy/IOT/blob/master/CayenneMQTT/Cicadacom%20LoRaRssi%201910.bas
<table>
<tr><td colspan = "6">5 bytes</td><tr>
<tr>
<td>Header</td><td>PicAxe Channel</td><td>Data low byte</td><td>Data high byte</td><td>Checksum</td>
</tr><tr>
<td>:0</td><td>Letter - see below</td><td>xx</td><td>xx</td><td>byte0 XOR byte1 XOR byte2 XOR byte3 XOR byte4</td><td>
</tr>
</table>
<h2> Cicadacom Data Representation </h2>
<table>
<tr>
<td>Data Type</td><td>DO / DI</td><td>Units</td><td>Data Structure</td><td>PicAxe Channel</td><td>Cayenne Channel</td><td>Notes</td>
</tr><tr>
<td>Logitude-Deg</td><td>Analog Input</td><td>Degrees Whole</td><td>Int</td><td>G</td><td>7</td>
</tr><tr>
<td>Logitude-dec</td><td>Analog Input</td><td>Degrees Decimal</td><td>Word</td><td>H</td><td>8</td>
</tr><tr>
<td>Longitude-Deg</td><td>Analog Input</td><td>Degrees Whole</td><td>Int</td><td>I</td><td>9</td>
</tr><tr>
<td>Longitude-dec</td><td>Analog Input</td><td>Degrees Decimal</td><td>Int</td><td>J</td><td>10</td>
</tr><tr>
<td>Data</td><td>Analog Input</td><td>Varies</td><td>Varies</td><td>K</td><td>11</td><td>Variable of interest - eg RSSI</td>
<tr>
<td>Battery</td><td>Analog Input</td><td>millVolts</td><td>Word</td><td>L</td><td>12</td>
</tr>
<tr>
<td>Button & Switch</td><td>Digital Output</td><td>Binary</td><td>byte</td><td>M</td><td>13</td>
</tr>
<tr>
<td>Slider</td><td>Analog Output</td><td>percent</td><td>byte</td><td>N</td><td>14</td>
</tr>
</table>