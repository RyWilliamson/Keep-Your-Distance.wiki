The app will perform the Central role - meaning that it will be scanning for devices to connect to.  
The esp32 will perform the Peripheral role - meaning that it will be advertising it is available for connection.  
Once this connection is made they start transferring GATT metadata.  
Both devices will act as a GATT client and a GATT server.  
When reading interaction data the app is the GATT client and the esp32 is the GATT server.  
When configuring device function the app is the GATT server and the esp32 is the GATT client.  