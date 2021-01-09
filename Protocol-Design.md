[[https://github.com/RyWilliamson/Keep-Your-Distance/blob/master/images/protocol_design.png|alt=Protocl Design Architecture Diagram]]

### RSSI Packet Diagram
[[https://github.com/RyWilliamson/Keep-Your-Distance/blob/master/images/rssi_packet.png|alt=RSSI Packet Diagram]]

### Bulk RSSI Packet Diagram
[[https://github.com/RyWilliamson/Keep-Your-Distance/blob/master/images/bulk_packet.png|alt=Bulk RSSI Packet Diagram]]

### Config Packet Diagram
[[https://github.com/RyWilliamson/Keep-Your-Distance/blob/master/images/config_packet.png|alt=Config Packet Diagram]]

Heartbeat Service and Configuration Service both can act as connection points to the device, main initial connection should be done through heartbeat service on the connection characteristic

- Heartbeat Service
    - Connection Characteristic - Used as an initial connection point, auto connect can be setup from here on
        - **Phone Initiates, Device Responds**
        - Properties: Read
    - ~~Ping Characteristic - Checks to see if Esp32 is still alive - also let's the esp32 know the device is still listening.~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~If not connected the phone will try to connect to the last connected esp32 mac address~~
        - ~~Properties: Read~~
    - ~~Battery Characteristic - Check the battery level of the esp32.~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~Probably out of scope as would require some electronics setup  - was marked could have in MOSCOW. (Would require voltage divider sending signal into a pin on the board, then have the board do some processing on this)~~
        - ~~Properties: Read~~
        - Ping not needed as there is auto reconnect functionality within Android's Bluetooth functionality. Battery is not doable without electronic circuitry so will not be done.
- RSSI Service
    - RSSI Characteristic - Sends RSSI value when device scans another esp32 device.
        - **Device Initiates, Phone Responds**
        - If phone not connected or no response, will queue this interaction in an internal buffer (maybe display queue size on screen?)
        - Properties: Read, Notify, Indicate
    - Bulk RSSI Characteristic - Sends all RSSI values in device buffer to phone on connect.
        - **Device Initiates, Phone Responds**
        - Properties: Read, Notify, Indicate
    - Bulk RSSI Acknowledge Characteristic - Sends acknowledgement to device so that it will send the next item in the buffer. 
        - **Phone Initiates, Device Responds**
        - Properties: Read, Notify, Indicate
- Device Advertising Service
    - Advertisement Characteristic - Just the characteristic and service than the esp32 can use to scan for each other.
        - **No initiation or response, just concurrent advertising and scanning**
        - (Not sure if necessary yet, could piggyback off another service but this is more clear)
        - Properties: None?
- Configuration Service
    - ~~Distance Characteristic~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~Properties: Read, Write~~
    - ~~Measured Power Characteristic~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~Part of a pre-set environment configuration~~
        - ~~Properties: Read, Write~~
    - ~~Environment Variable Characteristic~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~Part of a pre-set environment configuration~~
        - ~~Properties: Read, Write~~
    - ~~Advertising Interval Characteristic~~
        - ~~**Phone Initiates, Device Responds**~~
        - ~~Part of a pre-set environment configuration~~
        - ~~Properties: Read, Write~~
    - Config Characteristic
        - **Phone Initiates, Device Responds**
        - Replacement for the above characteristics - sends all the data in a single packet - this is more reliable and easier for the device and app to manage.
        - Properties: Read, Write, Notify, Indicate
    - Config Acknowledgement Characteristic
        - **Device Initiates, Phone Responds**
        - Allows the app to know the device has successfully stored the new config information so the device can update the synched status for feedback to user.
        - Properties: Read, Write, Notify, Indicate
