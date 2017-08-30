## Gigabit Ethernet connection

Using the Ethernet cable that came with your sensor, you can connect your VI Sensor to a computer or to a network switch. Please note that the network and the computer should support Gigabit Ethernet as a 100 MBit LAN does not provide sufficient bandwidth for the sensor data. If you dont have a Gigabit Ethernet port but a USB 3.0 port (for example in the Odroid-XU board), a USB3.0 to GigE adapter should work fine. We successfully tested the ASIX AX88179 chipset which is widely available. Any other standard-compliant USB3.0 dongle should do the job. As the Ethernet port on the sensor does not follow Ethernet standards, use only the provided cable to connect your sensor to either your PC or a network hub/switch.

When the sensor is powered-up (boot up can take up to 20-30s) and connected directly to your computer, the sensor will act as a DHCP server and you will obtain an IP (most likely 10.0.0.5). In case the sensor is connected to a network with an existing DHCP server, the sensor should automatically disable its own DHCP server and obtain an IP from the network.

It is possible to change the _own IP_ of the VI-Sensor by logging into the server (`ssh root@10.0.0.1`), remounting the `rootfs` as read/write (`mount -o remount,rw /`) and changing the `OWN_IP` variable in `/home/root/scripts/ipconf.bash`. 
> Be aware that due to tampering with the sensor over ssh the sensor might become unusable. 

## Powering the Sensor

### USB3

You can use the provided USB 3.0 micro-b cable to power your sensor. Your USB controller on your computer should be able to provide at least 500 mA. If your USB port provides less than 500 mA, the sensor might still start up, but the image stream will be flickering in this case.

### 12V power supply

Otherwise, you can connect your sensor to a 12 V power supply using the Molex Micro-Fit 3.0 connector and contacts supplied with the sensor. Please refer to the figure below for polarity information. The input voltage can vary from 10-15V, so connecting the sensor directly to a battery is feasible.

![Powering VI-Sensor](https://raw.githubusercontent.com/wiki/omaris/test_wiki/images/vi-sensor-power.png)
