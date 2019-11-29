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
}</pre> This will give you a Pi with a command prompt.
<h2>Install required software</h2>
<h3>Update Raspbian to latest versions</h3><pre>sudo apt-get update
sudo apt-get upgrade</pre><h3>Add additional required packages</h3><pre>pi@raspberrypi:~ $ sudo apt-get install git python-pip python3-pip</pre>
<h2>Set up GitHub</h2><pre>clone the IOT repository into your new machine<pre>
pi@raspberrypi:~ $ git clone https://github.com/SteveCossy/IOT.git
</pre><h2>Set up Python</h2><pre>pip3 install toml  uuid sys
python3 MkAuthSettings.py 6375a470-cff9-11e7-86d0-83752e057225 26e1dc13f900da7b30b24cad4b320f9bc6dd0d78 f69ea390-f519-11e9-b49d-5f4b6757b1bf
</pre>

 <pre>

