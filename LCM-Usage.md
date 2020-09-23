### What is LCM 
Lightweight Communications and Marshalling (LCM) is a set of libraries used for message passaging and \
data marshalling. It provides a publish/subscribe message passing model, and is a form of UDP \
communication - meaning if packets are lost we are not notified. 

On the rover, it is used to facilitate communication between applications running on computers connected \
by a shared Ethernet network.

### Usage 
A more through guide can be found on the [mrover-workspace wiki](https://github.com/umrover/mrover-workspace/wiki/LCM). \
The steps shown here are fairly brief and don't go beyond what we use LCM for on embedded software. 

#### Define a Message 
Message definitions are language independent, and thus can be used by rover applications of any language. \
The syntax for type definition is similar to C.
Create a file called <message>.lcm in the rover_msgs folder in the mrover-workspace. If the message is a \
command, its name should have the suffix Cmd. If it contains data, it should have the suffix Data. \
For example, `RGBData.lcm`. 

Here is an example of a struct that will send data from the RGB sensors \
```// RGBData.lcm 
package rover_msgs; 

struct RGBData { 
    int8_t r; 
    int8_t g; 
    int8_t b; 
} 
```
It will publish the data to the `"/rgb_data"` channel

#### Publishing Data 
In your `__main__.py` file, you will publish to this channel. \
You'll have some form of this in your code. 

```
import lcm  # import lcm library
from rover_msgs import RGBData

lcm_ = lcm.LCM()  # initialize LCM


def main():
    <code to initialize rgb sensor>
    while(1):
        rgb = RGBData()

        rgb.r = <code to get r value from sensor>
        rgb.g = <code to get g value from sensor>
        rgb.b = <code to get b value from sensor>

       lcm_.publish("/rgb_data", rgb.encode())



if __name__ == "__main__":
    main()
```
#### Subscribing to Channels 


### Issues 

#### LCM echo is displaying when the publisher/subscriber programs are run on the same host, but not on two different hosts (the beaglebone and a laptop)
Make sure both hosts are connected to the same wifi network and the the firewall is off on the laptop. \
This issue has to do with how the messages are being routed. \
`sudo su` on the host \
Find the variable associated with the ip address of the beaglebone `192.168.7.2` \
Copy and paste the variable name and type \
`bbbnet=<variable>` \
`sudo ifconfig $bbbnet multicast` \
`sudo route add -net 224.0.0.0 netmask 240.0.0.0 dev $bbbnet` 







