### What ROS version do I need to run the VI-Sensor?
- The sensor has been extensively tested under ROS Hydro and Indigo. Older version most likely work as well, even though we have not tested it.

***

### What Operating Systems are supported by the VI-Sensor?
- The driver currently officially supports Ubuntu 12.04. 14.04 is currently being tested. We are also using the VI-Sensor on Mac OSX 10.7 machines (both using ROS and stand-alone). However, officially we are only providing support for Ubuntu machines.

- If you want to use the sensor in Windows, the users are encouraged to use a Virtual Machine. Refer to this section for more details.

- It is noted that the host driver is open source and it should be fairly easy to compile the driver on Windows systems as it only uses a set of standard libraries such as boost.
***

### Why is my sensor not detected?
- If you have problems detecting the sensor, connect the sensor directly to your PCs ethernet port and do a power cycle. It is important that your ethernet port is configured to be operated in DHCP mode where you automatically receive an IP. After a few seconds after booting up your sensor, you should get an IP from the sensor, namely 10.0.0.5 . If not, try running: 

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

### Connecting to a specific IP
- If you know the IP of the sensor in your network, you can set it manually by changing the following line in the visensor_node repository:

```c++
try {`
  `drv_.init();`
`} catch (visensor::exceptions const &ex) {`
  `ROS_ERROR("%s", ex.what());`
  `exit(1);`
`}
```

to

```
try {`
    `drv_.init("XXX.XXX.XXX.XXX");`
  `} catch (visensor::exceptions const &ex) {`
    `ROS_ERROR("%s", ex.what());`
    `exit(1);`
 `}
```

Where XXX.XXX.XXX.XXX stands for the IP of the sensor

***

### Orientation from imu0 message
- The ADIS IMU provides angular rates, accelerations, magnetic field and pressure. However, there is no attitude estimator included. We are currently working on a complementary filter that will fuse the inertial data in order to obtain an attitude estimate. 

***

### Using visual odometry and the IMU
- Currently, our customers use KF framework such as msf https://github.com/ethz-asl/ethzasl_msf to fuse the odometry output with the IMU. We are currently working on a tightly coupled visual-inertial odometry solution that we want to make available to our customers.
***
### 
- 
***
Open Points:
- the disparity output is very noisy?
- rosrun visensor_node visensor_node: If there is an error (most likely failed autodiscovery), please refer to the FAQ.