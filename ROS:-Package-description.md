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
