![Trackathon](https://user-images.githubusercontent.com/37293282/45109836-f7e7ff80-b140-11e8-94ec-8191ebc6851d.png)


```
cloud:
GUI:    https://130.61.84.222:4443
REST:    https://130.61.84.222:4442/rest/trackathon

[
{
"site":      "yourUserAccoutName",
"collector": "123",					// must be unique for several devices
"timestamp": "1536151106",			// e.g  epochTime format
"device":    "d4e6b7d51bd5",		// e.g. MAC
"point":     "staticmac",
"value":     1
},
….
]
```

![grafik](https://user-images.githubusercontent.com/37293282/45094618-1a1b5680-b11c-11e8-833b-26cc1e1d4732.png)

![grafik](https://user-images.githubusercontent.com/37293282/45094696-46cf6e00-b11c-11e8-8fd4-3f35aa894c2a.png)

e.g. store your data in buffer:

```
now = time(nullptr);	//LOGLN(ctime(&now));
			struct tm * timeinfo;
			time(&now);
			timeinfo = localtime(&now);

			strcat(jsonBuffer, "{\"site\":"); 	strcat(jsonBuffer, "\"christin\"");
			strcat(jsonBuffer, ",");
			strcat(jsonBuffer, "\"collector\":"); 	strcat(jsonBuffer, "123");
			strcat(jsonBuffer, ",");
			char time_c[13];
			sprintf(time_c, "%d", now);
			strcat(jsonBuffer, "\"timestamp\":"); 	strcat(jsonBuffer, "\""); strcat(jsonBuffer, time_c);  strcat(jsonBuffer, "\"");
			strcat(jsonBuffer, ",");
			strcat(jsonBuffer, "\"device\":"); 		strcat(jsonBuffer, "\"");  strcat(jsonBuffer, deviceMacAddr); strcat(jsonBuffer, "\"");
			strcat(jsonBuffer, ",");
			strcat(jsonBuffer, "\"point\":"); 	strcat(jsonBuffer, "\"staticmac\"");
			strcat(jsonBuffer, ",");
			strcat(jsonBuffer, "\"value\":"); 	strcat(jsonBuffer, "1");
			strcat(jsonBuffer, "},");
```

a sniplet on how to feed your data into the cloud:

```
// Master is connected to The cloud and we have NEW Data

		String data_length = String(strlen(jsonBuffer) + 1); //Compute the data buffer length
		client.println(F("POST /rest/scounter/MG/devices HTTP/1.1"));    // Make a HTTP request: /posts..ok: "POST /api/scanner  HTTP/1.1"
		client.println(F("Host: 130.61.84.222"));
		client.println("Connection: close");
		client.println(F("Cache-Control: no-cache"));
		client.println(F("Content-Type: application/json"));
		client.print(F("Content-Length: "));  client.println(data_length);
		client.println();
		client.println(jsonBuffer);
```

[Example Code](https://github.com/telekom/dthack18/tree/master/ExampleCodes/backend)