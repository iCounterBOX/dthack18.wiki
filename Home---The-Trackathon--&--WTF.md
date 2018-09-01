**WTF  we are doing here?**

In our DTHACK18 - **[the trackathon](https://www.eventbrite.de/e/dthack18-wifi-trackathon-by-deutsche-telekom-registrierung-48911410345?ref=enivtefor001&invite=MTQ4NDM5MDQvY2hyaXN0aW4ua29zc0B0LXN5c3RlbXMuY29tLzA%3D%0A&utm_source=eb_email&utm_medium=email&utm_campaign=inviteformalv2&utm_term=attend)** - we will introduce you into some topics of the so called **WiFi-Tracking**!

..from www:

We detect Devices which send so called WiFi-Beacons ( mobile, NB, SmartWatch, TomTom,….)
Users have to do nothing to be detected as the WiFi and Bluetooth radios integrated in their smartphones 
(mobile, hands-free and cell phones) periodically send a "hellow!" message telling about their presence.
•	The MAC address of the wireless interface, which allows to identify it uniquely.
•	The strength of the signal (RSSI), which gives us the average distance of the device from the scanning point.
•	The vendor of the smartphone (Apple, Samsung, etc)
•	The WiFi Access Point where the user is connected (if any). E.g SSID
•	Wi-Fi by constantly sending out probes looking for networks
•	Android does passive scans, it listens for beacons
•	set up a device to purely sit silent and listen for these probe requests, then write the MAC address and timestamp to a file
Example of information monitored by the WiFi Scanner:
DB ID 	Timestamp 	        MAC 	                AP 	        RSSI 	Vendor
53483 	2012-04-24 07:56:25 	C4:2C:03:96:0E:4A 			69 	Apple
53482 	2012-04-24 09:11:26 	D8:2A:7E:10:1E:63 	myNiceBar 	60 	Nokia Corporation

just detects the "beacon frames" originated by the WiFi and Bluetooth radios integrated in the smartphones. Users just need to have the WiFi radio ON with the visible option activated.

In both WiFi and Bluetooth radios these zones can also be increased or decreased by using a different antenna for the module as it counts with an standard N-Male connector. The default antenna which comes with the scanning modules is an omnidirectional antenna with a gain of 5 dBi.

**Some good explanation of those probeRequests:**

Probe-Request-Buffer-Struct - !the original Struct is from Espresif!! The MIT License (MIT)
[https://github.com/ly0/esp8266-smartlink](https://github.com/ly0/esp8266-smartlink)
[https://github.com/ly0/esp8266-smartlink/blob/master/network_80211.h](https://github.com/ly0/esp8266-smartlink/blob/master/network_80211.h)

[ProbeRequest Packs](https://www.carvesystems.com/blog/advanced-esp-part-one-simple-sniffer/):
https://www.carvesystems.com/blog/advanced-esp-part-one-simple-sniffer/

Wifi-Scan [Example](https://www.carvesystems.com/blog/advanced-esp-part-one-simple-sniffer/)

Data structures
Several data structures are used (but not exposed, i.e. they need to be explicitly declared in the user program) by the SDK to represent these two kinds of packets:

![structure wifi](https://www.carvesystems.com/media/filer_public_thumbnails/filer_public/af/b7/afb7a40d-7053-48b9-b130-f0f4976e7ad7/sniffer_data_structures.png__1280x720_q85_crop_subsampling-2_upscale.jpg)
 
**Which Device( e.g microController) is able to do such SCANS?**

Basically every Router at “home” which is able run some Monitor-Mode and some WireShark your fine.
But then you ONLY “see”  devices are “around” this Router. 
We focus Usecases which collect huge amounts of such Devices …for Example in a MESH or Network. Even more collect all those Data to SHOW “Moves” of Devices or HeatMaps  vor very specific UseCases.

ALL this is possible with this BUG:       the   [NodeMcu Lolin ESP8266 E-12 ( espressif )](https://bbs.espressif.com/)

![Node](https://cdn.instructables.com/FCL/V0OG/IVO7W206/FCLV0OGIVO7W206.LARGE.jpg?auto=webp&width=678)

In this first **Trackathon** we introduce you into this fantastic world of the W**iFi-Scans**! We will start with some "Hallo World" and will end in more compex examples. Together we will _BrainStorm and see_ what ideas and useCases we´ll getting out of that.

_**Let´s start Coding**_


Credits and thanks

[NodeMcu](http://nodemcu.com/index_en.html#fr_54747661d775ef1a3600009e); 
[FirmWare](https://github.com/nodemcu/nodemcu-firmware/releases); 
[Espressif](http://www.espressif.com/en);
[kalanda](https://github.com/kalanda/esp8266-sniffer);
[Neil Kolban](https://github.com/nkolban);
[Neil Kolban](http://neilkolban.com/tech/esp8266/);
[track-mobiles-banned-by-City-of-London](http://www.telegraph.co.uk/technology/news/10237811/Bins-that-track-mobiles-banned-by-City-of-London-Corporation.html);
[have-you-been-your-smartphones-wi-fi-is-telling-everyone](http://arstechnica.com/information-technology/2014/11/where-have-you-been-your-smartphones-wi-fi-is-telling-everyone/);
[passive-wifi-tracking](http://edwardkeeble.com/2014/02/passive-wifi-tracking/);
[IEEE 802.11 frame format](http://www.studioreti.it/slide/802-11-Frame_E_C.pdf);
[esp8266 Forum](http://www.esp8266.com/viewtopic.php?f=6&t=1589);
[Antony Cartwright](https://www.youtube.com/watch?v=NEo1WsT5T7s); 
[sho8c1rkut](https://www.instructables.com/id/Getting-Started-With-ESP8266LiLon-NodeMCU-V3Flashi/); 

_AND..many many more we read and studied the last year!_

