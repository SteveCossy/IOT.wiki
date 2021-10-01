Page last updated 1 October 3pm
## People in the Project
* Andrew Hornblow who is an electronics genius who has designed, developed, and manufactures a variety of sensors and other electronics.
* Elise Smith a researcher who discusses requirements with Andrew
* LJ (Lei Ju) is a recent post-grad graduate who has created, and hosts, a Node Red site that gets subscribes to Penguin data.  http://leiju.org:1880/  Andrew has done most of the site development
* Sherman Perry writes javascript and other code for the project
* Nate is a current post-grad student who has a personal interest in learning how to use data analysis languages.  Easiest way to do this is to have some real data to practise on.

## History
For a long time, Andrew has been providing technical assistance to researchers interested in supporting the penguin population around the coast of New Plymouth.  Andrews role in the research is to monitor characteristics of penguin burrows in real time.  This season saw the introduction of RFID tags in some penguins, with Andrew making RFID readers in various formats.  Photos in this album show a lot of details of the project: https://photos.app.goo.gl/CCsQzZSRJTfXYcYb9

## Data Gathering
Typically, Andrew's sensor devices (shown in some of the photos above) use low energy, short range, wireless (RF) devices to send sensor data to a gateway.  The gateway is typically a Raspberry Pi with an appropriate RF receiver, which gathers the data and sends it to a cloud provider 'Cayenne'.  Cayenne is an MQTT broker.  Their servers receive data from authenticated gateways.  Other servers can 'subscribe' and receive copies of any data that is 'published' by a gateway.  Cayenne also provides excellent visualization of live data, but Cayenne does not keep all data points for more than a day or so.  Older data is accumulated - Seconds are accumulated into minutes, minutes into hours, hours into days etc.

I have a server at Whitireia which uses Python files to subscribe to various Cayenne data streams, and keep a permanent copy of that data.  Today I downloaded all current data files and stored the copies here: https://w2shared-my.sharepoint.com/:f:/g/personal/steve_cosgrove_whitireia_ac_nz/Eua_C7BdzVBJpCL3ZXViBYgBGrijhxLtqKgaxlA1ka3B4A?e=HYhlVB

The code running on that server is described here: https://github.com/SteveCossy/IOT/wiki/CayenneMQTT

## Data File Format
Filenames are of the format: `<device id>_<Channel number>`  It appears that current Penguin data all has the device id of `adeef670-4bcd-11eb-b767-3f1a8f1211ba_6`

Each line of a data file is in this format: `<timestamp>,<device id>,<data value>`

Each channel collects data from one sensor.  Some examples can be found by observing the live Cayenne data views:

https://cayenne.mydevices.com/shared/60bb14fd2a964b08bc38200e

Channel    Purpose
* 1   Ambient Temperature outside a penguin burrow.
* 2   Temperature inside nest (burrow?) 14
* 3   Temperature inside nest 09
* 4   Temperature inside nest 08
* 5    Battery status on the same sensor

https://cayenne.mydevices.com/shared/60b815952a964b08bc333d91/
* Channels 30 - 33 - RFID values observed in each burrow

The data currently being collected includes channel numbers 1 - 26 for environment and battery data, and 30-33 for RFID data.  Andrew might be able to give us a list of what is being recorded in each channel.

The penguin data can be broadly identified by observing values:
* 0 - 30 will most likely be degrees celsius.
* 2700 - 6000 will most likely be battery voltages in millivolts.
* Higher values will most likely be RFID values for passing penguins

## Objectives:
This data could be analysed to get information such as:
### Penguin behaviour:
* Which burrows are in use by which penguins (among the few that have RFID chips).
* How often penguins come and go from each burrow (indicated by changing temperatures).
* Which burrows have eggs being incubating (temperature never drops to zero as there is always a bird there incubating the egg).
* When bird roll the eggs over or swap incubating duties (each causes a different, distinctive. fluctuation in temperatures - Andrew might be able to supply examples, or there might be some in the Google Album above).
* How often, at what time, and other characteristics can be determined about penguins visiting each others burrows.
### Battery data:
* What is a typical battery charge / discharge cycle (if there is a 'typical')
* What is the correlation between temperature and battery charging rate (high temperature should indicate more sun, and more charge).
* Which batteries show signs of not being able to hold a full charge.

