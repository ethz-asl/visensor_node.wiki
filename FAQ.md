### What ROS version do I need to run the VI Sensor?
- The sensor has been extensively tested under ROS Hydro and Indigo. Older version most likely work as well, even though we have not tested it.

***

### What Operating Systems are supported by the VI Sensor?
- The driver currently officially supports Ubuntu 12.04 and 14.04. We are also using the VI Sensor on Mac OSX 10.7 machines (both using ROS and stand-alone). However, officially we are only providing support for Ubuntu machines.

- If you want to use the sensor in Windows, the users are encouraged to use a Virtual Machine. Refer to [this](VM-Support) section for more details.

- It is noted that the host driver is open source and it should be fairly easy to compile the driver on Windows systems as it only uses a set of standard libraries such as boost.

***

###  Which version of boost library is needed to compile the interface with ROS?

- The ROS-interface compiles with the standard boost versions of 12.04, 13.04, 13.10 and 14.04.

***

### Why is my VI Sensor not detected?
- If you have problems detecting the sensor, connect the sensor directly to your PCs ethernet port and do a power cycle. It is important that your ethernet port is configured to be operated in DHCP mode where you automatically receive an IP. A few seconds after booting up your sensor, you should get an IP from the sensor, namely 10.0.0.5 . If not, try running: 

```
sudo dhclient eth0
```
assuming that eth0 is the network interface of your ethernet adapter

- If you still do not get an IP, please contact our support support@skybotix.com

***

### Firmware version not compatible
- Please make sure that you've successfully...

   1. updated the sensor according to the visensor_tools readme: https://github.com/skybotix/visensor_tools

   2. Pull the newest version of libvisensor: https://github.com/ethz-asl/libvisensor

   3. Pull and build the newest version of the visensor_node: https://github.com/ethz-asl/visensor_node

***

###  How to set a static ip address to the Skybotix Vi-sensor?

Map a static IP to your sensor using its MAC address. This is done in the DHCP settings of your router.
For getting the MAC address of the sensor you can ssh the sensor and run `ifconfig`.

***

### Connecting to a specific Sensor IP
- If you use the ROS visensor_node, use the option to either define the `sensorIp` or `sensorId` parameter as described [here](Configuring-the-Sensor).

***

### Orientation from imu0 message
- The ADIS IMU provides angular rates, accelerations, magnetic field and pressure. However, there is no attitude estimator included. We are currently working on a complementary filter that will fuse the inertial data in order to obtain an attitude estimate. 

***

### Using visual odometry and the IMU
- Currently, our customers use KF framework such as msf https://github.com/ethz-asl/ethzasl_msf to fuse the odometry output with the IMU. We are currently working on a tightly coupled visual-inertial odometry solution that we want to make available to our customers.

***

###  Questions?

- Please contact our support support@skybotix.com 

***

Open Points:
- the disparity output is very noisy?
