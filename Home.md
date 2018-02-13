## Raspberry-pi-playground wiki!

ROS Raspberry Pi 3 image file (Ubuntu Mate Xenial 16.04 and ROS Kinetic) is downloaded from [German Robotics](http://www.german-robot.com/2016/05/26/raspberry-pi-sd-card-image/).

* SSH of Ubuntu Mate is disabled with a default setting. 
To turn it on, put `ssh` file on boot directory.
* Tools you need to use raspberry pi
   * Nodejs tools
     * [node-red](https://nodered.org/docs/hardware/raspberrypi)
   * Python tools
     * pip - A tool for installing Python packages; you need `get-pip.py`.
        * useful pip commands : install, uninstall, list, show, freeze
     * virtualenv - a tool to isolate application specific dependencies from a shared Python installation.

### Communication
  #### [__blupy__](https://github.com/IanHarvey/bluepy)- Python interface to Bluetooth LE on Linux 
[documentation-bluepy](http://ianharvey.github.io/bluepy-doc/)<br>
Installation from the source and buil locally

```bash  
    $ git clone https://github.com/IanHarvey/bluepy.git 
    $ cd bluepy 
    $ python setup.py build 
    $ sudo python setup.py install
 ```
Command-line tools from _BlueZ_ is good for debugging.<br>
There are instructions for building _BlueZ_ on the Raspberry Pi at [RPi Bluetooth LE](http://www.elinux.org/RPi_Bluetooth_LE).<br>

#### bluez mini tutorial
To scan ble devices, **first make sure bluetooth is turned on** <br>
`sudo hciconfig hci0 up`<br>
`sudo hcitool lescan` <br>
Connect with _gatt_ <br>
`gatttool -I -b MAC-address` <br>
Mac-address is something like `BC:6A:29:AC:48:40` <br>
Type `exit` to get out of bluez command line mode <br>
#### bluepy command-line programs
To scan ble devices <br>
`$ sudo blescan` <br> 
python code : scanExample.py <br>

```python
from bluepy.btle import Scanner, DefaultDelegate

class ScanDelegate(DefaultDelegate):
    def __init__(self):
        DefaultDelegate.__init__(self)

    def handleDiscovery(self, dev, isNewDev, isNewData):
        if isNewDev:
            print "Discovered device: ", dev.addr
        elif isNewData:
            print "Received new data from", dev.addr

scanner = Scanner().withDelegate(ScanDelegate())
devices = scanner.scan(10.0)
```
Run it using python interactive mode <br>
`$ python -i scanExample.py ` <br>
Objects `devices` contains all info. about scanned ble devices.<br><br>
To find the name of a first device from scanned device objects 

```python 
name = devices[1].getValueText(9); print("name: ",name)
``` 

To find the name of a second device from scanned device objects  <br>

```python
 name = devices[2].getValueText(9); print("name: ",name)
```
To find the MAC address of a second device from scanned device objects  <br>

```python
 addr = devices[2].addr; print("MAC address: ",addr)
```
  

     