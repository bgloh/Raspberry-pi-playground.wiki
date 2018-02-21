# Raspberry-pi-playground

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

## Communication
  ### [__blupy__](https://github.com/IanHarvey/bluepy)- Python interface to Bluetooth LE on Linux
[documentation-bluepy](http://ianharvey.github.io/bluepy-doc/)<br>
Installation from the source and buil locally

```bash  
    $ git clone https://github.com/IanHarvey/bluepy.git
    $ cd bluepy
    $ python setup.py build
    $ sudo python setup.py install
 ```
Command-line tools from _BlueZ_ is good for debugging.<br>
There are instructions for building _BlueZ_ on the Raspberry Pi at <br>
* [RPi Bluetooth LE](http://www.elinux.org/RPi_Bluetooth_LE).<br>
* [Adafruit tutorial](https://learn.adafruit.com/reverse-engineering-a-bluetooth-low-energy-light-bulb/control-with-bluez) is really good.

### bluez how-to
To scan ble devices, **first make sure bluetooth is turned on** <br>
`sudo hciconfig hci0 up`<br>
`sudo hcitool lescan` <br>
Connect with _gatt_ <br>
`gatttool -I -b MAC-address` <br>
Mac-address is something like `BC:6A:29:AC:48:40` <br>
The `primary` command lists the available 'Services', which are groups containing 'Characteristics' - these are data items which can be read or written to the device.<br>
So, to read the device name you could use the `char-read-uuid` command, giving it the ID of the Bluetooth Device Name characteristic<br>
(ex) `char-read-uuid 00002a00-0000-1000-8000-00805f9b34fb` <br>
type **`help`** for detailed info. on bluez commands.
Type `exit` to get out of bluez command line mode <br>

### bluepy mini-tutorial
* #### scan example
To scan ble devices <br>
`$ sudo blescan` <br>
python code : [scanExample.py](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/scanExample.py) <br>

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

* #### connect example
python code : [connectExample.py](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/connectExample.py) <br>

To run `sudo python connectExample.py`

```python
from bluepy.btle import UUID, Peripheral
import time
import struct


# encoding TI uuid
def _TI_UUID(val):
    return UUID("%08X-0451-4000-b000-000000000000" % (0xF0000000+val))

# cc2540 sensorTag MAC address
sensorTagMACaddress = "BC:6A:29:AC:48:40"

#sensor on-off
# sturct.pack convert python value into C type
# B : unsigned char
sensorOn  = struct.pack("B", 0x01)
sensorOff = struct.pack("B", 0x00)

#Accelerometer sensor ble info of cc2540
svcUUID  = _TI_UUID(0xAA10) # accelerometor service uuid
dataUUID = _TI_UUID(0xAA11) # accelerometor data uuid
confUUID = _TI_UUID(0xAA12) # accelerometer configuration uuid


# connect
device = Peripheral(sensorTagMACaddress)
print('waiting for ble peripheral to connect ...')
# get services
service = device.getServiceByUUID(svcUUID);

# get control characteristics handle
confChar = service.getCharacteristics(confUUID) [0]
# get data characteristics handle
dataChar = service.getCharacteristics(dataUUID) [0]

# turn sensor on
confChar.write(sensorOn)

# wait until sensor is ready
time.sleep(2)

# read sensor value
data = dataChar.read()

# convert C-type into python value : 'bbb' => singed char
rawData = struct.unpack('bbb',data)
print(rawData)

# turn sensor off
confChar.write(sensorOff)

# disconnect
device.disconnect()

```
**code explanation**

Python struct package allows data type conversion between python data type and C data type. For detailed info, refer to [python struct library docs](https://docs.python.org/2/library/struct.html).
```Python
sensorOn  = struct.pack("B", 0x01)
```
Encode 4 byte UUID into TI UUID

```python
svcUUID  = _TI_UUID(0xAA10)
```


* #### notification example
python code : [notificationExample.py](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/notificationExample.py) <br>

To run `sudo python notificationExample.py`

```python
# notification example for accelerometer of cc2540 sensortag
from bluepy.btle import DefaultDelegate, UUID, Peripheral
import struct
import time

class mDelegate(DefaultDelegate):
    def __init__(self):
        DefaultDelegate.__init__(self)
        # ... initialise here

    def handleNotification(self, cHandle, data):
    	# ... perhaps check cHandle
        # ... process 'data'
        if cHandle==48:
        	print 'accelerometer data'
    	# read sensor value
    	data = dataChar.read()
		# convert C-type into python value : 'bbb' => singed char
        accRawData = struct.unpack('bbb',data)
        print(accRawData)


# Initialisation  -------
# encoding TI uuid
def _TI_UUID(val):
    return UUID("%08X-0451-4000-b000-000000000000" % (0xF0000000+val))

# cc2540 sensorTag MAC address
sensorTagMACaddress = "BC:6A:29:AC:48:40"

#sensor on-off
# sturct.pack convert python value into C type
sensorOn  = struct.pack("B", 0x01)
sensorOff = struct.pack("B", 0x00)
notificationOn = struct.pack('<bb', 0x01, 0x00)
notificationOff = struct.pack('<bb', 0x00, 0x00)


#Accelerometer sensor ble info of cc2540
svcUUID  = _TI_UUID(0xAA10) # accelerometor service uuid
dataUUID = _TI_UUID(0xAA11) # accelerometor data uuid
confUUID = _TI_UUID(0xAA12) # accelerometer configuration uuid


p = Peripheral( sensorTagMACaddress )
p.setDelegate( mDelegate() )

# Setup to turn notifications on, e.g.
# service
svc = p.getServiceByUUID( svcUUID )
confChar = svc.getCharacteristics( confUUID )[0]
dataChar = svc.getCharacteristics( dataUUID )[0]
notifyDescriptor = svc.getDescriptors(forUUID=0x2902)[0]

# turn sensor on
confChar.write(sensorOn)

# start notification
notifyDescriptor.write(notificationOn)

# Main loop --------

while True:
    if p.waitForNotifications(1):
        # handleNotification() was called
        continue

    print "Waiting..."
    # Perhaps do something else here
```

**code explanation** <br>
To **enable notification** from ble peripherals, notification must be enabled by writing to a special characteristic configuration. The SensorTag can be configured to send notifications for every sensor by writing **“01 00”** to the characteristic configuration **< GATT_CLIENT_CHAR_CFG_UUID>** whose UUID is **0x2902** for the corresponding sensor data, the data is then sent as soon as the data has been updated(source: [TI cc2540 sensortag wiki](http://processors.wiki.ti.com/index.php/SensorTag_User_Guide)).<br>
*`<bb` means little-endian binary encoding*.
```python
notificationOn = struct.pack('<bb', 0x01, 0x00)
notificationOff = struct.pack('<bb', 0x00, 0x00)
notifyDescriptor = svc.getDescriptors(forUUID=0x2902)[0]
notifyDescriptor.write(notificationOn)
```
If notafication is sucessful and subscribed data is updated, the new data is available in callback class named **"mDelegate()"**. `data` variable holds new update data and `cHandle` has integer identification number for updated data field. Integer id. no. for `accelerometer data` is `48`. For more info. on `sensortag cc2540` uuid and handles, refer to **[SensorTag-Gatt-Serve doc](https://github.com/bgloh/Raspberry-pi-playground/blob/master/BLE_SensorTag_GATT_Server.pdf)**.  

```Python
class mDelegate(DefaultDelegate):
    def __init__(self):
        DefaultDelegate.__init__(self)
        # ... initialise here

    def handleNotification(self, cHandle, data):
        # ... perhaps check cHandle
        # ... process 'data'
        if cHandle==48:
            print 'accelerometer data'
        # read sensor value
        data = dataChar.read()
        # convert C-type into python value : 'bbb' => singed char
        accRawData = struct.unpack('bbb',data)
        print(accRawData)
```
##### [bluepy ble class implementation](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/sensorClassExample.py)

```Python
from bluepy.btle import UUID, Peripheral
import time
import struct
# encoding TI uuid
def _TI_UUID(val):
    return UUID("%08X-0451-4000-b000-000000000000" % (0xF0000000+val))

class sensorBase:
    #sensor on-off
    sensorOn  = struct.pack("B", 0x01)
    sensorOff = struct.pack("B", 0x00)

    # intialize
    def __init__(self,periph,svcUUID,confUUID,dataUUID):
        self.periph = periph
        self.svcUUID = _TI_UUID(svcUUID)
        self.confUUID = _TI_UUID(confUUID)
        self.dataUUID = _TI_UUID(dataUUID)
        self.service = None
        self.confChar = None
        self.dataChar = None

    def enable(self):
        self.service = self.periph.getServiceByUUID(self.svcUUID)
        self.confChar = self.service.getCharacteristics(self.confUUID)[0]
        self.dataChar = self.service.getCharacteristics(self.dataUUID)[0]
        self.enabled = self.confChar.write(self.sensorOn)
    def read(self):
        return self.dataChar.read()
    def readSetting(self):
        return self.confChar.read()
    def disconnect(self):
        self.periph.disconnect()

sensorTagMACaddress = "BC:6A:29:AC:48:40"

#Accelerometer sensor ble info of cc2540
accSvcUUID  = 0xAA10 # accelerometor service uuid
accDataUUID = 0xAA11 # accelerometor data uuid
accConfUUID = 0xAA12 # accelerometer configuration uuid

# connect sensorTag
p = Peripheral(sensorTagMACaddress)
# instantiation of accelerometer object
accel = sensorBase(p,accSvcUUID,accConfUUID,accDataUUID)
# enable acceleromter
accel.enable()
# wait until sensor is ready
time.sleep(2.0)
# read data
rawData=struct.unpack('bbb',accel.read())
print(rawData)
#disconnect
accel.disconnect()
```
##### [multi-sensors class implementation](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/sensorClassMultiSensorExample.py)

```Python
from bluepy.btle import UUID, Peripheral
import time
import struct
# encoding TI uuid
def _TI_UUID(val):
    return UUID("%08X-0451-4000-b000-000000000000" % (0xF0000000+val))

class sensorBase:
    #sensor on-off
    sensorOn  = struct.pack("B", 0x01)
    sensorOff = struct.pack("B", 0x00)

    # intialize
    def __init__(self,periph,svcUUID,confUUID,dataUUID):
        self.periph = periph
        self.svcUUID = _TI_UUID(svcUUID)
        self.confUUID = _TI_UUID(confUUID)
        self.dataUUID = _TI_UUID(dataUUID)
        self.service = None
        self.confChar = None
        self.dataChar = None

    def enable(self):
        self.service = self.periph.getServiceByUUID(self.svcUUID)
        self.confChar = self.service.getCharacteristics(self.confUUID)[0]
        self.dataChar = self.service.getCharacteristics(self.dataUUID)[0]
        self.confChar.write(self.sensorOn)
    def read(self):
        return self.dataChar.read()
    def readSetting(self):
        return self.confChar.read()
    def disconnect(self):
        self.periph.disconnect()

sensorTagMACaddress = "BC:6A:29:AC:48:40"

#Accelerometer sensor ble info of cc2540
accSvcUUID  = 0xAA10 # accelerometor service uuid
accDataUUID = 0xAA11 # accelerometor data uuid
accConfUUID = 0xAA12 # accelerometer configuration uuid#Accelerometer sensor ble info of cc2540

#Ir temperature sensor
irTempSvcUUID  = 0xAA00 # ir temp sensor service uuid
irTempDataUUID = 0xAA01 # ir temp sensor data uuid
irTempConfUUID = 0xAA02 # ir temp sensor configuration uuid

# connect sensorTag
p = Peripheral(sensorTagMACaddress)

# instantiation of accelerometer object
accel = sensorBase(p,accSvcUUID,accConfUUID,accDataUUID)
# instantiation of ir temp sensor object
irTemp = sensorBase(p,irTempSvcUUID,irTempConfUUID,irTempDataUUID)
# enable acceleromter
accel.enable()
# enable ir temperature sensor
irTemp.enable()
# wait until sensor is ready
time.sleep(2.0)
# read 3 signed bytes data
rawAccel=struct.unpack('bbb',accel.read())

# read 2 unsigned 16 bits data
(objT, ambT) = struct.unpack('HH', irTemp.read())
ambienTempInDegree = ambT/128.0;
print 'raw-accel:{0:s}'.format(rawAccel)
print 'temperature[deg]:{0:2.1f}'.format(ambienTempInDegree)
#disconnect
accel.disconnect()
irTemp.disconnect()

```

##### [multi service notification class example](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/sensorClassNotificationExample.py)
Temperature, accelerometer, simple key, and test services are implemented using sensorBase class. SensorBase class takes 3 inputs; peripheral, service UUID, data UUID, configuration UUID, and sensor-on data. Sensors of TI Sensortag have different ways of turning it on.
```Python
from bluepy.btle import UUID, Peripheral, DefaultDelegate
import time
import struct

# sensor notification handle of TI cc2540 sensorTag
sensors = {'accel':{'name': 'accelerometer','handle' : 48}, \
            'temp' :{'name': 'IR temperature','handle' : 37}, \
            'key' :{'name': 'simple key','handle' : 107}
           }

# encoding TI uuid
def _TI_UUID(val):
    return UUID("%08X-0451-4000-b000-000000000000" % (0xF0000000+val))

# notification callback
class mDelegate(DefaultDelegate):
    def __init__(self):
        DefaultDelegate.__init__(self)
        # ... initialise here
    def handleNotification(self, cHandle, data):
    	# check cHandle and process 'data'
        if cHandle == sensors['temp']['handle']:
            # read 2 unsigned 16 bits data
            (objT, ambT) = struct.unpack('HH', data)
            ambienTempInDegree = ambT/128.0
            print sensors['temp']['name'] + ':' + '{0:2.1f}'.format(ambienTempInDegree)
        elif cHandle == sensors['accel']['handle']:
            accRawData = struct.unpack('bbb',data)
            print sensors['accel']['name'] + ':' + '{0:s}'.format(accRawData)
        elif cHandle == sensors['key']['handle']:
                keyData = struct.unpack('B',data)
                print sensors['key']['name'] + ':' + '{0:d}'.format(keyData[0])
        else:
            print (cHandle)

class sensorBase:
    #sensor and notification on-off
    #sensorOn  = struct.pack("B", 0x01)
    sensorOff = struct.pack("B", 0x00)
    notificationOn = struct.pack('<bb', 0x01, 0x00)
    notificationOff = struct.pack('<bb', 0x00, 0x00)

    # intialize
    def __init__(self,periph,svcUUID,dataUUID,confUUID,sensorOn):
        self.periph = periph
        self.svcUUID = _TI_UUID(svcUUID)
        self.confUUID = _TI_UUID(confUUID)
        self.dataUUID = _TI_UUID(dataUUID)
        self.sensorOn = sensorOn
        if (svcUUID == 0xFFE0):
            self.service = self.periph.getServiceByUUID(svcUUID)
        else:
            self.service = self.periph.getServiceByUUID(self.svcUUID)
        self.confChar = None
        self.dataChar = None
        self.notifyDescriptor = None

    def enableSensor(self):
        self.confChar = self.service.getCharacteristics(self.confUUID)[0]
        self.confChar.write(self.sensorOn)

    def enableNotification(self):
        self.notifyDescriptor = self.service.getDescriptors(forUUID=0x2902)[0]
        self.notifyDescriptor.write(self.notificationOn)

    def readData(self):
        self.dataChar = self.service.getCharacteristics(self.dataUUID)[0]
        return self.dataChar.read()

    def readConfiguration(self):
        return self.confChar.read()

    def writeData(self,data):
        self.dataChar = self.service.getCharacteristics(self.dataUUID)[0]
        self.dataChar.write(data)

    def writeConfiguration(self,data):
        self.confChar = self.service.getCharacteristics(self.confUUID)[0]
        self.confChar.write(data)

    def disconnect(self):
        self.periph.disconnect()

#sensorTag MAC address
sensorTagMACaddress = "BC:6A:29:AC:48:40"

#Ir temperature sensor
irTempSvcUUID  = 0xAA00 # ir temp sensor service uuid
irTempDataUUID = 0xAA01 # ir temp sensor data uuid
irTempConfUUID = 0xAA02 # ir temp sensor configuration uuid
irTempSensorOn = struct.pack("B", 0x01)

#Accelerometer sensor ble info osensorOn  = struct.pack("B", 0x01)f cc2540
accSvcUUID  = 0xAA10 # accelerometor service uuid
accDataUUID = 0xAA11 # accelerometor data uuid
accConfUUID = 0xAA12 # accelerometer configuration uuid
accSensorOn = struct.pack("B", 0x01)

# simple key service for cc2540 sensortag: notification only
keySvcUUID = 0xFFE0
keyDataUUID = 0xFFE1
keyConfUUID = 0x0000
keySensorOn = 0 # 0 means none

# test service : LED cc2540 sensorTag
testSvcUUID  = 0xAA60 # accelerometor service uuid
testDataUUID = 0xAA61 # accelerometor data uuid
testConfUUID = 0xAA62 # accelerometer configuration uuid
testSensorOn = 0 # 0 means none

# connect sensorTag
p = Peripheral(sensorTagMACaddress)

# set notification callback
p.setDelegate( mDelegate() )

# instantiation of sensor object
irTemp = sensorBase(p,irTempSvcUUID,irTempDataUUID,irTempConfUUID,irTempSensorOn)
accel = sensorBase(p,accSvcUUID,accDataUUID,accConfUUID,accSensorOn)
key = sensorBase(p,keySvcUUID,keyDataUUID,keyConfUUID,keySensorOn)
test = sensorBase(p,testSvcUUID,testDataUUID,testConfUUID,testSensorOn)

# enable sensor
irTemp.enableSensor()
accel.enableSensor()

# wait until sensor is ready
time.sleep(2)

# read sensor data couple of times for test
for i in range(1,3):
  rawAccel=struct.unpack('bbb',accel.readData())
  print 'rawAcceleration:{0:s}'.format(rawAccel)

# test LEDs
LED1blink = struct.pack('B',0x81)
LED2blink = struct.pack('B',0x82)
LEDoff = struct.pack('B',0x00)

test.writeConfiguration(LED1blink)
time.sleep(2)
test.writeConfiguration(LED2blink)
time.sleep(2)
test.writeConfiguration(LEDoff)

# enable notation for sensor
irTemp.enableNotification()
accel.enableNotification()
key.enableNotification()

# Main loop --------
while True:
    if p.waitForNotifications(1):
        # handleNotification() was called
       continue

    print "Waiting..."
    # Perhaps do something else here

```

### Curie nano (arduino 101)
#### Curie Nano BLE basic
*arduino sketch* : [CallbackLED.ino](https://github.com/bgloh/Raspberry-pi-playground/blob/master/arduino/CallbackLED/CallbackLED.ino)<br>
*python code* : [curieBleCallbackLED.py
](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/curieBleCallbackLED.py)


#### Curie IMU BLE
*arduino sketch* : [sketch_curieBleIMU.ino](https://github.com/bgloh/Raspberry-pi-playground/blob/master/arduino/sketch_curieBleIMU/sketch_curieBleIMU.ino)<br>
*python code* : [curieBleIMU.py](https://github.com/bgloh/Raspberry-pi-playground/blob/master/bluepy/curieBleIMU.py)

Curie nano  has a built-in imu sensors and bluetooth le module. Python code(curieBleIMU.py) connects to Curie Nano board and reads roll, pitch, and yaw from Curie Nano IMU module. For detailed info. on Curie BLE Arduino library refer to [Arduino Curie BLE Cores](https://github.com/arduino/ArduinoCore-arc32/tree/master/libraries/CurieBLE).

To send roll, pitch, yaw(RPY) over BLE, float type of RPY are 1) converted into `int16` data type and subsequently, 2) converted into array of `unsinged char` data type.

```C
void RollPitchYawByteStream(float roll, float pitch, float heading, uint8_t* RollPitchYawAngle){

   int16_t roll_int16, pitch_int16, yaw_int16; // roll, pitch, yaw int16 data types
   uint8_t RollM[2], PitchM[2], YawM[2]; // roll, pitch, and yaw angle arrays

    // roll, pitch, and yaw angles(degrees) multiplied by a factor of 10 and
    // converted into int16 data type
    roll_int16  =   (int16_t) ( roll * 10);
    pitch_int16 =   (int16_t) ( pitch * 10);
    yaw_int16   =   (int16_t) ( heading * 10);

    // convert int16 into unsigned int8
    convertInt16toUchar8_v2(roll_int16, RollM);
    convertInt16toUchar8_v2(pitch_int16, PitchM);
    convertInt16toUchar8_v2(yaw_int16, YawM);

   // put roll,pitch yaw byte into RollPitchYawAngleArray   
    RollPitchYawAngle[0] =  RollM[0];       // Roll High Byte
    RollPitchYawAngle[1] =  RollM[1];       // Roll Low Byte
    RollPitchYawAngle[2] =  PitchM[0];      // Pitch High Byte
    RollPitchYawAngle[3] =  PitchM[1];      // Pitch Low Byte
    RollPitchYawAngle[4] =  YawM[0];        // Yaw High Byte
    RollPitchYawAngle[5] =  YawM[1];        // Yaw Low Byte
}

```

To receive data using python module **bluepy**, arrays of unsigned char are converted into int16 with a python command `struct.unpack('>hhh',byteArrayFromCurieNanoBoard)`.

```python
for i in range(50):
 rpy=struct.unpack('>hhh',confChar.read())
 [roll,pitch,yaw]=np.array(rpy)/10
 time.sleep(0.2)
 print 'roll:{0:d} pitch:{1:d} yaw:{2:d}'.format(roll,pitch,yaw)
```
**Service name** : **EulerMonitor** <br>
**service UUID**  = '19B1180F-E8F2-537E-4F6C-D104768A1214'<br>
**configuration UUID** = '19B12A19-E8F2-537E-4F6C-D104768A1214' # Euler configuration char  uuid
