First we will install a FRESH arduino IDE ( the basic developer environment for this kind of microProcessors ).
e.g. the NodeMcu ESP8266 which we use for this Trackathon ( DTHACK18 ).

Material which you will need:

* 1 x usb Cable incl. Ferrit
* 1 x NodeMcu
* 1 x Your Computer

Please check if your driver was setup properly. 
There is a good [step by  step installation](https://www.makershop.de/ch340-341-usb-installieren/) ..
Setup the [USB Driver](http://www.wch.cn/download/CH341SER_ZIP.html)..

**You have now 2 Options to setup your IDE**:

* DTHACK18 provides a zipped Arduino IDE with some basic lib´s - The Quick and easy setup!
* Or you download the IDE diectly from [Arduino](https://www.arduino.cc/en/Main/Software)

In case of manual setup:

We recommend  to do the setup like default in the default folder ( important for the LIBS and stuff which we later will need !! )

Once the Ide is installed [check the board URL](https://www.makershop.de/nodemcu-installieren/) (e.g.)

**IDE Installation is DONE**

Connect the NodeMCU ESP8266 to the computer via the USB Cable - We recommend this [short video illustrating](https://www.youtube.com/watch?v=NEo1WsT5T7s)  this step!

ONLY if you setup manually: Like explained in the video Attention – There are a LIB-Manger and a **BOARD-Manager**!
We now adapt the BOARD-MANAGER and select: esp8266 by ESP8266 Community ( Version 2.4.2 )

!!WAIT..some time please...up to 20 Min!!  ( you can ignore this step if you use the prepared ZIP-IDE !! )

The IDE is almost ready..you should see something like THIS:...this is our First runnable code!
_void setup() {_
  _// put your setup code here, to run once:_
_}_
_void loop() {_
  _// put your main code here, to run repeatedly:_
_}_

[Select your Board and COM-Port](https://www.makershop.de/nodemcu-installieren/)!
Please Restart the IDE!!

**IDE is NOW connected to the NodeMCU and Ready for HELLO WORLD**

Now we will dry-run the IDE by just clicking the compile and Run:
* [select the NodeMCU..](https://cdn.instructables.com/F7W/UFMX/IVO7WEV1/F7WUFMXIVO7WEV1.LARGE.jpg)
* [DoubleCheck the COM-Port!](http://www.microdev.it/wp/wp-content/uploads/2016/10/PortaCom-1.png)..

Basic-Test of your IDE-Setup: 
[click verify](http://karma-laboratory.com/workshops/arduinoforprogrammers/images/verify_and_upload.png)
[click opload](http://karma-laboratory.com/workshops/arduinoforprogrammers/images/verify_and_upload.png)
[Result should look like this..](http://agcross.com/wp-content/uploads/2015/09/Flashing-custom-firmware-to-the-ESP8266-with-Arduino-IDE.png)

DONE :-)  the Arduino IDE for the NodeMCU is ready to use!

**Credits & Thanks to those guy´s, sources and pages:**

[Arduino for beginners](http://karma-laboratory.com/workshops/arduinoforprogrammers/installing_arduino.html); 
[Getting started with NodeMCU (ESP8266 tutorial #1)](https://www.youtube.com/watch?v=NEo1WsT5T7s);
[Installieren und Einrichtung von NodeMCU/ESP8266 Board für die Arduino IDE](https://www.makershop.de/nodemcu-installieren/);