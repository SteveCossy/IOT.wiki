[remote.it](https://remote.it/) is a service offering secure remote access to computers using a proxy server which the target machine sets up.  In this guide I am considering adding the remote.it service to a 64-bit Raspberry Pi which sets up the proxy server each time it boots.

Remote.it has a [downloads page](https://remote.it/downloads/) covering all options.  [We need the section for adding the service to an existing Pi.](https://remote.it/downloads/#kt-adv-heading_e6f0c2-25)

For the example in this document, [follow the instructions on this page.](https://support.remote.it/hc/en-us/articles/360047542051-Installing-remoteit-on-a-Raspberry-Pi-running-Raspbian-or-Raspberry-Pi-OS). Note that the only service you need is ssh.

[Once remote.it is installed, you can access it from this page](https://app.remote.it/?utm_source=website&utm_content=navigation_link).
Click the refresh icon in the top right.  If the target Pi is connected to the Internet and running OK, then the 'OFFLINE' status will change to bright blue 'CONNECTED'.  Click the blue box then 'Secure Shell Connection'.  This will give you some options for connecting to your Pi.  Copy the line that is something like:<br>
`ssh -l pi proxy71.rt3.io -p 36023`<br>and paste it into your favourite ssh command line client.  The easiest to find on a Windows system is the Windows Command Prompt.  Linux and Mac have a native command line.  There are numerous other clients that can be downloaded.

I have a remote Pi that uses a USB dongle to connect to the Internet.  After sending data the entire system is powered off.  I've added a delay to the startup script that enables this, so I have a few minutes to log in.  It a user is logged in, the machine doesn't shut down and power off.
<br>
`sleep $LOGINWAIT # give myself some more time to log in if I want to!`<br>
`userList=`\`users\` <br>
`if [ ${#userList} != "0" ]  # More than zero users logged in`<br>
`then`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo echo `date +%y%m%d%H%M` $userList Logged in - aborting script  >> $StatusLog`<br>
`else`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo echo `date +%y%m%d%H%M` Shutting down >> $StatusLog`<br>
`#`&nbsp;&nbsp;&nbsp;`sudo poweroff`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`python3 /home/pi/IOT/LoRaReAd/switchOff.py`<br>
`fi`<br>
[https://github.com/SteveCossy/IOT/blob/master/bash/startup.sh](https://github.com/SteveCossy/IOT/blob/master/bash/startup.sh)<br>

One function I want is to be able to retrieve data files from the remote machine.  To do this, I log in (to stop the target Pi being shut down):<br>
`ssh -l pi proxy71.rt3.io -p 36023`<br>
then from a different Linux machine where I keep my log backups:<br>
`scp -P 36023 pi@proxy71.rt3.io:/home/pi/trafficlogs/skinkpi-210117.log /home/cosste/skinkpi/trafficlogs/`<br>
You will probably be asked to confirm the identity of the remote machine.

[Remote.it provide an excellent Debugging and Support page.](https://support.remote.it/hc/en-us/categories/201836658-Debugging-and-support)

Running `remoteit` at the command line gives a good summary of options.

Remote.it is started (and can be stopped or disabled) using `systemctl`:<br>
`sudo systemctl status remoteit-headless`<br>
`sudo systemctl status it.remote.cli.service`<br>

Some other `systemctl` commands found useful:<br>
`systemctl --help`<br>
`sudo systemctl list-units`











