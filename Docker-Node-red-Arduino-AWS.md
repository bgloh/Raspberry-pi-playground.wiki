## How to start a Docker container with Serial Port access previlege
```bash
$ docker run -it -p 1880:1880            \
               --group-add dialout       \
               --device=/dev/ttyACM0     \
               --name mynodered nodered/node-red 
```
### node-red with Johny-five
```bash
$ docker run -it -p 1880:1880             \
             --group-add dialout          \
             --device=/dev/ttyACM0        \ 
             -v /home/pi/.node-red:/data  \
             --name mynodered-j5 bgloh/node-red:johny-five 

```
```bash
$ docker run -it -p 1880:1880 --group-add dialout --device=/dev/ttyACM0 -v /home/pi/.node-red:/data --name mynodered-j5 bgloh/node-red:johny-five 

```
## Johny Five
You may also use the popular Johnny-Five library as this adds capabilities like I2C.<br>
Another way is to make it available within functions. This can be achieved by editing the globalContextSettings sections of settings.js to be <br>

```javascript
functionGlobalContext: {
   jfive:require("johnny-five"),                        // this is the reference to the library
   j5board:require("johnny-five").Board({repl:false})   // this actually starts the board link...
},
```
We start the board link here so that multiple functions within the workspace can use it, though you should be careful to only access each pin once. <br>

Finally install the npm from within your Node-RED home directory <br>

```bash
 $ cd /usr/src/node-red
 $ npm install johnny-five
```
and then you may access all the richness of Johnny-Five from within functions.
```javascript
var five = context.global.jfive;    // create a shorter alias
var led = new five.Led(13);         // instatiate the led
led.blink(500);                     // blink it every 500 ms
```
Note: this is a simple, but poor example as the led pin is created each time the function is called… so only ok if you only deploy it and call it once.
<br>

#### Blink 2

The flow below shows a more advanced example that turns on and off a flashing led, and shows the use of context to hold the state and a single instance of the led pin.<br>

It can be imported to the workspace by using ctrl-c (copy) / ctrl-i (import) / ctrl-v (paste).

```javascript
[{"id":"62f58834.9d0a78","type":"inject","name":"","topic":"","payload":"1","payloadType":"string","repeat":"","crontab":"","once":false,"x":226,"y":326,"z":"359a4b52.ca65b4","wires":[["ae84ad08.517b5"]]},{"id":"ae84ad08.517b5","type":"function","name":"1 = start flash, 0 = stop","func":"var five = context.global.jfive;\ncontext.led = context.led || new five.Led(13);\ncontext.switch = context.switch || 0;\ncontext.switch = msg.payload;\nconsole.log(typeof(context.switch));\nif (context.switch == 1) {\n    context.led.blink(500);\n}\nif (context.switch == 0) {\n    context.led.stop().off();\n}\nreturn msg;","outputs":1,"noerr":0,"x":447,"y":349,"z":"359a4b52.ca65b4","wires":[["df638a80.209c78"]]},{"id":"df638a80.209c78","type":"debug","name":"","active":true,"console":"false","complete":"false","x":645,"y":349,"z":"359a4b52.ca65b4","wires":[]},{"id":"d79bc51d.286438","type":"inject","name":"","topic":"","payload":"0","payloadType":"string","repeat":"","crontab":"","once":false,"x":224.4000244140625,"y":364.60003662109375,"z":"359a4b52.ca65b4","wires":[["ae84ad08.517b5"]]}]
```
JohnyFive function node
```javascript
var five = context.global.jfive;
var board = context.global.j5board;

context.led = context.led || new five.Led(13);
context.switch = context.switch || 0;
context.switch = msg.payload;
console.log(typeof(context.switch));
if (context.switch == 1) {
    context.led.blink(500);
}
if (context.switch == 0) {
    context.led.stop().off();
}

board.on("exit", () => {
    context.led.off();
  });
return msg;
```

## Node-red MQTT AWS Thing settting
[AWS node-red MQTT setting](https://github.com/bgloh/node-red-aws/wiki/node-red-mqtt-settings)