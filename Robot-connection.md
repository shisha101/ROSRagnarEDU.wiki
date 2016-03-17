# To connect to Ragnar

## physical connections
 1. power on the robot
  * power supply
  * electronics power supply cable
  * connect the network cable to a switch or directly to the computer

## network configuration
 1. connect the USB (smoothie) and check the config file which is in the root directory of the smoothie for the static IP
  * **Note:** only static IP is being supported on ROS at the moment
  * change the IP to an IP that is free on the network
   * to check for free IP addresses you can use ``` ping xxx.xxx.xxx.xxx``` if there is no response ```Destination Host Unreachable``` it is very likely that the address is free. The config file should look like this
   ```
# uncomment the 3 below to manually setup ip address
network.ip_address                           10.17.88.39     # the IP address
network.ip_mask                              255.255.255.0     # the ip mask
network.ip_gateway                           10.17.88.254       # the gateway address
#network.mac_override                         xx.xx.xx.xx.xx.xx  # override the mac address, only do this if you have a conflict
   ```
  * safely unmount and disconnect the USB (**must**)
  * restart the robot by cutting the power and reconnecting
 2. verify that the IP is available by using ``` ping xxx.xxx.xxx.xxx``` if this succeeds use the same ip address in your web browser to open the web-interface 


## network connections

### directly to the computer
 1. make sure to adjust the connection (ip, gateway and netmask) to the appropriate values

 