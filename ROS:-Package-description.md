This node provides interface for I2C devices via ROS topics and services.

* Maintainer: Yury D. <SoulCrash@yandex.ru>
* Author: Yury D.
* Licence: MIT
* Source: https://github.com/YuryXW/i2c_interface
* Status: Maintained
* Tested on: ROS Kinetic

# 1. Node summary

This node provides a simple interface for I2C devices. While there is no direct advantage over writing your own node incorporating I2C, this node still may be handy in several situations.

Node sets up topic branch and service branch for each I2C device specified, and gives you a possibility to interact with I2C devices either via topics or services.

Please, note that I2C protocol is master driven, though reading via topics is limited. You may set up periodic polling of simple I2C device by specifying poll frequency and number of bytes to read in each poll. Additionally, you have an option to publish all responses from services to corresponding topics, which will give you an option to record your communication with I2C using rosbag.

Only the I2C Master mode is supported for this node, since many single board computers don't provide I2C slave option.

Tested on Orange PI Lite, Orange PI Zero and Raspberry PI 2.

In general, this thingamajig is most suitable for testing and learning purposes.

# 2. Installation
 TBA
# 3. Tutorials
 TBA
# 4. ROS API
## 4.1 i2c_interface_node
This is a default name of the node, you can and is expected to overwrite it via launch file. One node controls one I2C bus, in case you need to have an access to several I2C buses (like ```/dev/i2c-0``` and ```/dev/i2c-1```), use separate node for each bus.

Node works by providing each I2C device its own topic and service branch (depends on setup), and makes it possible to communicate between ROS and I2C device either using publishing to topics or using provided services to write string or byte data.

## 4.2 Parameters
## 4.2.1 General parameters
```i2c_device``` (string, default /dev/i2c-0)

I2C device in your system. Your device always will be a master when using this node.
Node will perform a check if this device can be accessed on startup, and if not the node will terminate.
If there will be problems in working with I2C after that, node will not terminate but will inform about 
encountered errors instead, 

```keep_open``` (boolean, default true)
   
If true, node will keep I2C device file opened. It seems this does not prevent an access from any other
programs from userspace assessing same I2C bus as well, so this is set to 'true' by default (speeds things up a little). Set it to 'false' it enable opening and closing I2C device file for each transaction, of in case you encouter some problems.

## 4.2.2 Slave device specific parameters
### Note:

You specify your slave devices by creating a branch in parameter tree (```device/your_device_name```). Node will automatically detect all devices specified. To add a device, it is mandatory to provide it's address by setting the parameter ```device/slave_device_name/address```. This will register your device in the node for further actions. You may pick any name for slave device you want. Address should be the slave I2C address. Remember, you can't have two devices with the same slave address on one I2C bus without them creating a lot of trouble.

### Parameters:

```device/slave_device_name/address``` (hexadecimal number)

I2C address of your slave device. Note, this is a hexadecimal number, node is expecting it and will understand it as hexadecimal value only! Don't use any '0x', '$', '#' or other HEX special marks.
Examples: 

```<param name="device/alice/address" value="11" />```

```<param name="device/bob/address" value="1F" />```

This parameter is mandatory to set up and register I2C slave device in the node.

```device/slave_device_name/address``` (boolean, default true)

Set this parameter to 'true' to enable services on the particular I2C slave (to send and receive data or setting poll interval). You can set it to 'false' to prevent ROS service space being "flooded" with services for devices you don't want (for example if you just want to poll a device periodically and publish result to a topic).

```device/slave_device_name/recv_topic/bytes``` (string)

This parameter specifies topic to publish bytes received from I2C device.
If this parameter is set and is not empty, this topic will be set for corresponding device.

```device/slave_device_name/recv_topic/string``` (string)

This parameter specifies topic to publish string received from I2C device.
If this parameter is set and is not empty, this topic will be set for corresponding device.


```device/slave_device_name/send_topic/bytes``` (string)

This parameter specifies topic for sending bytes to I2C device.
If this parameter is set and is not empty, this topic will be set for corresponding device.


```device/slave_device_name/send_topic/string``` (string)

This parameter specifies topic for sending string to I2C device.
If this parameter is set and is not empty, this topic will be set for corresponding device.

Note: you can set up 'string' and 'bytes' topics at the same time. Topics can be global, and you can publish and subscribe to the same topics for multiple I2C devices in case you need this kind of thing.

```device/slave_device_name/request/bytes``` (integer)

If this parameter is set and is greater than zero, it will mark a need to create periodic polling of I2C slave device.
Set this parameter to a count of bytes you need to receive periodically. The node will automatically publish data
to any corresponding 'recv' topics you've created. Note, that even if no topics are set up, device will be polled any way,

```device/slave_device_name/request/rate (integer)```

Request rate of polling in milliseconds. Can be set to zero to poll as fast as you can, but not recommended.

# 4.3 Topics
## 4.3.1 General topics

There are none for the moment.

## 4.3.2 Slave device specific topics
### Note:

You specify these topic names in your node parameters, there are no default names for then. Topics can be global or can be in specific namespace, this is up to you. Biggest advantage of topics is that they can be used on devices without i2c_interface package installed and without exporting services, like android phones or remote ROS machines with different package sets (this happens sometimes). Disadvantage is that due to nature of topics and I2C being master driven bus, you can't read data from I2C slave until master requests it either via service or setting poll intervals.

There are four topics in general you can specify for each device:

```send_string_topic``` (type: std_msgs/String)

Name of this topic is specified by ```device/slave_device_name/send_topic/string``` parameter. You can send string data to corresponding I2C device by publishing to this topic.


```send_bytes_topic``` (type: std_msgs/UInt8MultiArray)

Name of this topic is specified by ```device/slave_device_name/send_topic/bytes``` parameter. You can send string data to corresponding I2C device by publishing to this topic.

```recv_string_topic``` (type: std_msgs/String)

Name of this topic is specified by ```device/slave_device_name/send_topic/string``` parameter. Data obtained from I2C slave will be published to this one.

```recv_string_topic``` (type: std_msgs/UInt8MultiArray)

Name of this topic is specified by ```device/slave_device_name/send_topic/bytes``` parameter. Data obtained from I2C slave will be published to this one.


# 4.4 Services
## 4.4.1 General services
 
There are none for the moment.

## 4.4.2 Slave device specific services.
### Note:

In case you didn't disable this behavior for slave device, several services will be created for each of your I2C slaves in corresponding namespace branch. You can use these services to send data to and from I2C Slave, and also set polling.

### Services:

```/node_name/slave_device/read_bytes``` (type: i2c_interface/DeviceReadBytes)

This service provides reading data as bytes from I2C slave. You must specify the number of bytes to read in 'bytesToRead'. If 'publish' is set to 'true', response will be published to a corresponding recv topic (if exists), making it possible to record it via rosbag.
Returns data received as uint8 array, and number of bytes received.
In case of an error, received bytes number will be the following:
-1: IO error occurred.
-2: Setting slave address failed
-3: Error accessing I2C device file.

```/node_name/slave_device/read_string``` (type: i2c_interface/DeviceReadString)

This service provides reading data as bytes from I2C slave. You must specify the number of bytes to read in 'bytesToRead'. If 'publish' is set to 'true', response will be published to a corresponding recv topic (if exists), making it possible to record it via rosbag.
Returns data received as string, and number of bytes received.
In case of an error, received bytes number will be the following:
-1: IO error occurred.
-2: Setting slave address failed
-3: Error accessing I2C device file.

```/node_name/slave_device/write_bytes``` (type: i2c_interface/DeviceWriteBytes)

This service will send data to I2C slave device as bytes. If 'publish' is set to true, data will be published to corresponding 'send' topic (if exists), thus making it possible to record it via rosbag. Note, that in this case the result will always be 'success' due to nature of how topics work.
Returns number of bytes written, or an error code in case something pawsibly went wrong:
-1: IO error occurred.
-2: Setting slave address failed
-3: Error accessing I2C device file.

```/node_name/slave_device/write_string``` (type: i2c_interface/DeviceWriteString)

This service will send data to I2C slave device as string. If 'publish' is set to true, data will be published to corresponding 'send' topic (if exists), thus making it possible to record it via rosbag. Note, that in this case the result will always be 'success' due to nature of how topics work.
Returns number of bytes written, or an error code in case something pawsibly went wrong:
-1: IO error occurred.
-2: Setting slave address failed
-3: Error accessing I2C device file.

```/node_name/slave_device/set_poll``` (type: i2c_interface/DeviceSetPoll)

Sets the poll rate and number of bytes to read in each interval.

```/node_name/slave_device/stop_poll``` (type: i2c_interface/DeviceStopPoll)

Stops the poll. This is an empty service containing no messages.

# 5. Troubleshooting and bugs

Please, feel free to use [Github](https://github.com/YuryXW/i2c_interface/issues/new) to report any bug, it will be much appreciated. However, since I do not own Tango Device, there might be a large delay in fixing any issue found.