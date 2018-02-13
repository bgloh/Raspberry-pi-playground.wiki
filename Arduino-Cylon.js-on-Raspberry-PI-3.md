## Cylon.js on Raspberry pi3
Cylon.js is a JavaScript framework for robotics, physical computing, and the Internet of Things. It makes it incredibly easy to command robots and devices.

* Download node.js modules
`$ npm install cylon-firmata cylon-gpio cylon-i2c` <br>
* Flash Arduino with `StandardFimrata`
* Run </t> `$ sudo node script.js`

a simple program (script.js)

```javascript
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