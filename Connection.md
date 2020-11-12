The app will perform the Central role - meaning that it will be scanning for devices to connect to.  
The esp32 will perform the Peripheral role - meaning that it will be advertising it is available for connection.  
Once this connection is made they start transferring GATT metadata.  
Both devices will act as a GATT client and a GATT server.  
When reading interaction data the app is the GATT client and the esp32 is the GATT server.  
When configuring device function the app is the GATT server and the esp32 is the GATT client.

As a battery consideration the [Android documentation](https://developer.android.com/guide/topics/connectivity/bluetooth-le#java) states the following:  
- As soon as you find the desired device, stop scanning.
- Never scan on a loop, and set a time limit on your scan. A device that was previously available may have moved out of range, and continuing to scan drains the battery.  