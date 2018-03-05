### serial communication using python
"Serial Communication is one of the most important type of communication for Embedded Engineers, as it is simple as compared to other types of communication and most of the embedded devices still use this communication and that's why to connect these devices with Raspberry Pi, serial communication is must. Using serial communication in Raspberry Pi is little bit tricky, but after this tutorial you will be able to successfully use Serial Communication in Raspberry Pi using Python programming language." ==> [source:embeddedlaboratory.blogspot.com/2017/03/serial-communication-in-raspberry-pi.html](http://embeddedlaboratory.blogspot.com/2017/03/serial-communication-in-raspberry-pi.html)

prerequiste:
1.[Sparkfun binary tutorial](https://learn.sparkfun.com/tutorials/binary)

code : Arduino
```Arduino
char dataString[50] = {0};
int a =0;

void setup() {
Serial.begin(9600);              //Starting serial communication
}

void loop() {
  a++;                          // a value increase every loop
  sprintf(dataString,"%02X",a); // convert a value to hexa
  Serial.println(dataString);   // send the data
  delay(1000);                  // give the loop some break
}
```

code : Python
```Python
import serial

ser = serial.Serial('/dev/ttyACM0',9600)
s = [0,1]
while True:
	read_serial=ser.readline()
	s[0] = str(int (ser.readline(),16))
	print s[0]
	print read_serial
```
