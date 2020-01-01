### Configuring Raspberry Pi 3 for I2C
This contents are based on Adafruit PCA9685 tutorial, on-line link is [adafruit-16-channel-servo-driver-with-raspberry-pi.pdf](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-16-channel-servo-driver-with-raspberry-pi.pdf) and local copy is [here](https://github.com/bgloh/Raspberry-pi-playground/blob/master/adafruit-16-channel-servo-driver-with-raspberry-pi.pdf).

Download
```bash
sudo apt-get install python-smbus
sudo apt-get install i2c-tools
```

Add the following lines to `/etc/modules`. If you enable I2C through `$sudo config-raspi` command on raspberry pi3, you don't need to add these lines.<br>
```bash
i2c-dev
i2c-bcm2708 # it looks like we don't need this.
```

Add the following lines to `/boot/config.txt`. If you enable I2C through `$sudo config-raspi` command on raspberry pi3, you don't need to add these lines.<br>
```bash
dtparam=i2c_arm=on
dtparam=i2c1=on # it looks like we don't need this.
```


Issue following command to check recognized i2c devices<br>
`sudo i2cdetect -y 1`

You should see

![i2c_detect.png](https://github.com/bgloh/Raspberry-pi-playground/blob/master/img/i2c_detect.png)

Now you should be able to acces I2C and SMBus devices using Python.

#### python smbus example
[python-smbus doc](https://pypi.python.org/pypi/smbus2/0.2.0): This is smbus2 doc but you can use it for smbus. Just change the module name `smbus2` to `smbus`. That's it.

**Read a byte**
```python
from smbus import SMBus
# Open i2c bus 1 and read one byte from address 0x04, offset 0
bus = SMBus(1)
b = bus.read_byte_data(0x04, 0)
print(b)
bus.close()
```
**Read a byte using ‘with’** :
This is the very same example but safer to use since the smbus will be closed automatically when exiting the with block.
```python
from smbus import SMBusWrapper

with SMBusWrapper(1) as bus:
    b = bus.read_byte_data(0x04, 0)
    print(b)
```

**Write a byte**
```python
from smbus2 import SMBusWrapper

with SMBusWrapper(1) as bus:
    # Write a byte to address 0x04, offset 0
    data = 1
    bus.write_byte_data(0x04, 0, data)
```

##### Case study 1: connection with Arduino
 A connection between Arduino and Raspberry pi 3. <br>

 | Pin | Raspberry 3 | Arduino |
 | :---: |:-----------:|:---------:|
 | SDA | 3 | A4  |
 | SCL | 5 | A5  |
 | GND | 9 | gnd |

Arduino code :[code-name](link)<br>
When a number `1` is sent to Arduino through I2C address `0x04`, led(pin 13) toggles.
```Arduino
#include <Wire.h>

#define SLAVE_ADDRESS 0x04
int number = 0;
int state = 0;

void setup() {
pinMode(13, OUTPUT);
Serial.begin(9600); // start serial for output
// initialize i2c as slave
Wire.begin(SLAVE_ADDRESS);

// define callbacks for i2c communication
Wire.onReceive(receiveData);
Wire.onRequest(sendData);

Serial.println("Ready!");
}

void loop() {
delay(100);
}

// callback for received data
void receiveData(int byteCount){

while(Wire.available()) {
number = Wire.read();
Serial.print("data received: ");
Serial.println(number);

if (number == 1){

if (state == 0){
digitalWrite(13, HIGH); // set the LED on
state = 1;
}
else{
digitalWrite(13, LOW); // set the LED off
state = 0;
}
}
}
}

// callback for sending data
void sendData(){
Wire.write(number);
}
```
##### Case study2 : PCA9685 control
General description of PCA9685 : The PCA9685 is an I2C-bus controlled 16-channel LED controller optimized for Red/Green/Blue/Amber (RGBA) color backlighting applications. Each LED output has its own **12-bit resolution (4096 steps)** fixed frequency individual PWM controller that operates at a programmable frequency from a typical of **24 Hz** to **1526 Hz** with a duty cycle that is
adjustable from **0 % to 100 %** to allow the LED to be set to a specific brightness value. All outputs are set to the same PWM frequency. We will use [Adafruit library](https://github.com/adafruit/Adafruit_Python_PCA9685).For detailed info. on pca9685, refer to
[pca9685 datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf).

"The PCA9685 is powered by 3.3 V supply on the Pi(labelled VCC on the servo breakout). Because the servos have different power requirements-typically a 5 V supply and as much as a couple hundred mA per servoe-they are powered from a separate power supply, labelled V+. "(**from Adafruit 16 Channel Servo Driver with Raspberry Pi tutorial**)

###### Servo motor control
How a servo-motor works<br>
![servo-pwm.jpg](https://github.com/bgloh/Raspberry-pi-playground/blob/master/img/servo-pwm.jpg)

**python code** : [simpletest.py](https://github.com/adafruit/Adafruit_Python_PCA9685/tree/master/examples)

#### Resolution of servo motor control
`1 ms` is equivalent to `180 degrees` which can be rewritten as `0.18 deg/microsecond`. PWM resolution(`12 bit`) is period/2^12 = 1/60/4096 = `4 microsecond`. Hence, **angle resolution** is _0.18 deg/microsecond_ x _4 microsecond_ = `0.72 degrees`.  

**code explanation** <br>
Initialize
```Python
import time

# Import the PCA9685 module.
import Adafruit_PCA9685

# Initialise the PCA9685 using the default address (0x40).
pwm = Adafruit_PCA9685.PCA9685()
```
Set pwm frequency
```Python
# Set frequency to 60hz, good for servos.
pwm.set_pwm_freq(60) # period 16.7ms
```

Move servo from `0` to `min angle` and then to `max angle`. When servo min is set to `150`, assuming `60 Hz` PWM frequency, the pulse width is `1000/60x150/4096 = 0.6 ms` and with a servo max set to `600`, the pulse width is `1000/60x600/4096 = 2.3 ms`.

```Python
# Configure min and max servo pulse lengths
servo_min = 150  # Min pulse length out of 4096
servo_max = 600  # Max pulse length out of 4096
# Move servo on channel O between extremes.
# set_pwm(channel, on, off):
pwm.set_pwm(0, 0, servo_min)
time.sleep(1)
pwm.set_pwm(0, 0, servo_max)
time.sleep(1)
```
![image](https://github.com/bgloh/Raspberry-pi-playground/blob/master/img/pca9685%20pwm%20setting%20schematic.png)(source : [pca9685 datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf) )

### ESC control
**ESC Specifics** :
The role of the ESC is to take a RC PWM control signal (pulse between **1000 and 2000 microseconds**) in, and use that to control the power to the motor so the motor spins with different amounts of power in forward or reverse. Again, **1500 microseconds** typically means **"center"** which for the motor means "dead stop."
<br>
For 60 Hz of PWM frequency, a dead center, i.e. zero velocity can be achieved by setting the pwm count of `370`, `pwm.set_pwm(channel, 0, 370)`. The pulse width for the dead center calculation : 370 x 1/60/4096 = 1505 microseconds. <br>

#### python code for forward and backward motion of esc
```python
# Basic motor test of Donkey Car
 
import time
import Adafruit_PCA9685
# instantiation 
pwm=Adafruit_PCA9685.PCA9685()
 
# set pwm frequency to 60 Hz
pwm.set_pwm_freq(60)
 
neutralPostion = 370  # 1500 microseconds of pulse width for 60 Hz pwm
ch = 12 # esc channel on pca
 
def initialize():
    #set neutral position
    pwm.set_pwm(ch,0,neutralPostion)
 
# forward motion
def f():
    pwm.set_pwm(ch,0,neutralPostion + 25)
    time.sleep(1)
    stop()
 
# backward motion
def b():
    pwm.set_pwm(ch,0,neutralPostion - 25)
    time.sleep(0.01)
    pwm.set_pwm(ch,0,neutralPostion)
    time.sleep(0.01)
    pwm.set_pwm(ch,0,neutralPostion - 25)
    time.sleep(1)
    stop()

# stop  
def stop():
    pwm.set_pwm(ch,0,neutralPostion)
```
 


