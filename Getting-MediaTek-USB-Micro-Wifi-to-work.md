pi@ZIPgateway:~ $ dmesg | tail -30
[166017.878597] usb 1-1.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[166017.878609] usb 1-1.4: Product: WiFi
[166017.878619] usb 1-1.4: Manufacturer: MediaTek
[166017.878629] usb 1-1.4: SerialNumber: 1.0
[166017.982117] usb 1-1.4: reset high-speed USB device number 23 using dwc_otg
[166018.118670] mt76x0 1-1.4:1.0: ASIC revision: 76100002 MAC revision: 76502000
[166018.120482] mt76x0 1-1.4:1.0: Direct firmware load for mediatek/mt7610u.bin failed with error -2
[166018.121287] mt76x0: probe of 1-1.4:1.0 failed with error -2
[166042.013965] usb 1-1.4: USB disconnect, device number 23

https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=931561
pi@ZIPgateway:~ $ mkdir MediaTek
pi@ZIPgateway:~ $ cd MediaTek/
pi@ZIPgateway:~/MediaTek $ git clone https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
sudo mkdir /lib/firmware/mediatek/
cd linux-firmware/
sudo cp mediatek/mt7610u.bin /lib/firmware/mediatek/
rmmod mt76x0
sudo rmmod mt76x0
sudo modprobe mt76x0
ip add
/home/pi/IOT/test/WiFiLevel.sh
ip add
sudo cp  /etc/network/interfaces.d/Edup-ep-ms8512 /etc/network/interfaces.d/MediaTek
sudo nano  /etc/network/interfaces.d/MediaTek
sudo ifup wlan1
wpa_supplicant: /sbin/wpa_supplicant daemon failed to start
run-parts: /etc/network/if-pre-up.d/wpasupplicant exited with return code 1
ifup: failed to bring up wlan1

Not working yet!

