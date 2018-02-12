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
aa
     

     