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

#### Run Arduino and Raspberry Pi together
##### Use `temporal` module for interrupt-like time-critical routine processing !!
```javascript
var five = require("johnny-five");
var Raspi = require("raspi-io").RaspiIO;
var temporal = require("temporal");

var ports = [
        { id: "A", port: "/dev/ttyACM0" },
        { id: "rpi", io: new Raspi() }
];

var board = new five.Boards(ports).on("ready", function(){
        A = this[0];
        rpi = this[1];

var led_arduino = new five.Led({
        pin : 13,
        board: A
});

//
led_arduino.blink(250);

// Arduino REPL
this.repl.inject({
    // Allow limited on/off control access to the
    // Led instance from the REPL.
    on: function() {
      led_arduino.on();
    },
    off: function() {
      led_arduino.off();
    }
  });

var led_raspi = new five.Led({
        pin: 'GPIO21',
        board: rpi
});

led_raspi.blink(1000);

this.on("exit", function(){
        led_arduino.off();
        led_raspi.off();
});
```
``` javascript
/*
** Control Raspi AND Arduino
** (C) Dan Shaurette; licensed as CC-BY.
** http://creativecommons.org/licenses/by/4.0/
** March 17, 2017
** Using johnny-five.io
*/

var five = require("johnny-five");
var Raspi = require("raspi-io");
var ports = [
  { id: "mega", port: "/dev/ttyACM0" },
  { id: "rpi3", io: new Raspi() }
];

new five.Boards(ports).on("ready", function() {
  var aled = new five.Led({
    pin: 13,
    board: this.byId("mega")
  });

  var pled = new five.Led({
    pin: "P1-13",
    board: this.byId("rpi3")
  });

  aled.blink();
  pled.blink();

  this.on("exit", function() {
    aled.off();
    pled.off();
  });
});
```