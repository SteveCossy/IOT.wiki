First catch your Pi <small>(with reference to https://www.womensbookshop.co.nz/p/nz-non-fiction-first-catch-your-weka-a-story-of-new-zealand-cooking)</small>
These instructions are written for:
* Installation from a Windows PC
* Raspbian Lite, from: https://www.raspberrypi.org/downloads/raspbian/
* Command Line

Install Raspbian on your Micro SD card by following the instructions here: https://www.raspberrypi.org/documentation/installation/installing-images/README.md 
Enable booting to the command line: https://www.raspberrypi.org/documentation/remote-access/ssh/
Insert your Micro SD card.  The boot partition will open in File Explorer, probably D:
Open a Windows command prompt and run the command 'copy con ssh'.  Hit enter then <ctrl>Z:<pre>D:\>copy con ssh
^Z</pre>Put the Micro SD card into a working Pi, and follow these instructions to get wifi working if necessary:
<br>https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md<pre>pi@raspberrypi:~ $ sudo nano /etc/wpa_supplicant/wpa_supplicant.conf</pre> ... and add text something like ...<pre>
network={
        ssid="NewtownCommunity"
        psk=18d31932d1a4a7dc722d6cdcf015cce8ab3b3415e2b07b1928ddd3311d749665
}/pre>


