After the basic setup of the Arduino IDE it is now time for our first "Hallo Wold".
It´s just to see if everything is working Fine and properly..

This is your setup:

[Arduino IDE is UP and running](https://github.com/iCounterBOX/dthack18/wiki/dthack18----ARDUINO-IDE-(integr.-devel.-environment))
Please connect the NodeMcu via Usb to your computer..

Please select the **BLINK.INO** in Arduino IDE..

![BLINK.ino](http://loop2loop.net/dthack18/photos/halloWorld_1.jpg) 

OR just copy´n´Paste this code: [dthack18_HalloWorld_Blink.ino](https://github.com/iCounterBOX/dthack18/blob/master/ExampleCodes/dthack18_HalloWorld_Blink.ino)

Its also possible just to double-Click this .ino file...the IDE will open it as well

**Please take care** that this little adaption was made in your code:
_pinMode(2, OUTPUT);     // Initialize the LED_BUILTIN pin as an output_
..this is necessary for the NodeMcu pinout...

To run this code on the MCU we have to Verify, Build and upload - in doubt please check again the [IDE introduction](https://github.com/iCounterBOX/dthack18/wiki/dthack18----ARDUINO-IDE-(integr.-devel.-environment))..

The **Blue LED **will blink with some Delay from 1s and 2s