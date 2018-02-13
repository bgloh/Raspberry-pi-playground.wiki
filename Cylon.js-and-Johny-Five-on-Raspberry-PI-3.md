## Cylon.js on Raspberry pi3
Cylon.js is a JavaScript framework for robotics, physical computing, and the Internet of Things. It makes it incredibly easy to command robots and devices.

* Download node.js modules
`npm install cylon-firmata cylon-gpio cylon-i2c` <br>
* Flash Arduino with `StandardFimrata`
* Run </t> `$ sudo node script.js`

```javascript
// script.js
var Cylon = require('cylon');
 
// define the robot 
var robot = Cylon.robot({
  // change the port to the correct one for your Arduino 
  connections: {
    arduino: { adaptor: 'firmata', port: '/dev/ttyACM0' }
  },
 
  devices: {
    led: { driver: 'led', pin: 13 }
  },
 
  work: function(my) {
    every((0.5).second(), my.led.toggle);
  }
});
 
// connect to the Arduino and start working 
robot.start();
```

<br>

**`cycle-ble` is not working on Raspberry pi3**

## Johny-Five on Raspberry pi 3
Johnny-Five is an Open Source, Firmata Protocol based, IoT and Robotics programming framework, developed at Bocoup. Johnny-Five programs can be written for Arduino (all models), Electric Imp, Beagle Bone, Intel Galileo & Edison, Linino One, Pinoccio, pcDuino3, Raspberry Pi, Particle/Spark Core & Photon, Tessel 2, TI Launchpad and more! <br>

#### npm package:
Install the module with: <br>
`npm install johnny-five` <br>
To run : <br>
`node script.js` <br>

```javascript
// script.js
var five = require("johnny-five");
var board = new five.Board();
 
board.on("ready", function() {
  // Create an Led on pin 13
  var led = new five.Led(13);
  // Blink every half second
  led.blink(500);
});
```
