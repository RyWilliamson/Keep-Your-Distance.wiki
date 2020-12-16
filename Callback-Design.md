All global callbacks will call the fragment callback function at the end of execution.  
### Global  
- onDiscoveredPeripheral - Just call fragment function
- onScanFailed - Just call fragment function
- onConnectedPeripheral - Setup BLE Peripheral and connected
- onConnectionFailed - Connected to false, null peripheral and characteristics
- onDisconnectedPeripheral - Connected to false, null peripheral and characteristics
- onServicesDiscovered - Verify all services available, if not report error and disconnect
- onCharacteristicUpdate - Handle RSSI reading and storing

### Connect Page  
- onDiscoveredPeripheral - Add to spinner
- onScanFailed - Report nothing found / scan failed
- onConnectedPeripheral - Switch to device info view, add Device to database if not exists
- onConnectionFailed - Report connection failed error
- onDisconnectedPeripheral - Not too sure yet what exactly needs to happen here. Exists to cover edge cases of a disconnection in the case of not all services being discovered.

### Info Page  
- onDisconnectedPeripheral - Switch to device connection page
- onCharacteristicUpdate - Update info with new totals

### Graph Page  
- onConnectedPeripheral - Change icon in top right to connected
- onDisconnectedPeripheral - Change icon in top right to disconnected

### Settings Page
- onConnectedPeripheral - Change icon to connected and show connected components
- onDisconnectedPeripheral - Change icon to disconnected and hide connected components