Put the following two files into the same folder:
* [https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/MQTTUtils.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/MQTTUtils.py)
* [https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/SerialTest.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/SerialTest.py)

This sequence shows the result of plugging four UARTs into a Pi 3B ver 1.2

`pi@raspberrypi:~/IOT/LoRaReAd $ python3 SerialTest.py`<br>
`Onboard port is:/dev/ttyAMA0`<br>
`USB port(s):`

`pi@raspberrypi:~/IOT/LoRaReAd $ python3 SerialTest.py`<br>
`Onboard port is:/dev/ttyAMA0`<br>
`USB port(s):USB0,`

`pi@raspberrypi:~/IOT/LoRaReAd $ python3 SerialTest.py`<br>
`Onboard port is:/dev/ttyAMA0`<br>
`USB port(s):USB0,USB1,`

`pi@raspberrypi:~/IOT/LoRaReAd $ python3 SerialTest.py`<br>
`Onboard port is:/dev/ttyAMA0`<br>
`USB port(s):USB2,USB0,USB1,`

`pi@raspberrypi:~/IOT/LoRaReAd $ python3 SerialTest.py`<br>
`Onboard port is:/dev/ttyAMA0`<br>
`USB port(s):USB3,USB2,USB0,USB1,`

To assign the correct serial port value, regardless of Pi model, use something like:

`from MQTTUtils import PiSerial`<br>
`SERIAL_PORT = PiSerial()['Onboard']`

Example is here: [https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/LoRa_to_MQTT.py](https://github.com/SteveCossy/IOT/blob/master/LoRaReAd/LoRa_to_MQTT.py)
