Interacting with BLE devices needs specific conditions under which it will possible. To find out what is the current state of the Bluetooth Adapter two functions are available:
```swift
let state: BluetoothState = manager.state
```
The above function returns `BluetoothState` enum, that corresponds to `CBManagerState` enum.

All APIs are working only when active state is `BluetoothState.poweredOn`. Example of observing for that state:
```swift
let disposable = manager.observeState()
     .startWith(state)
     .filter { $0 == .poweredOn }
// now you can do next actions on manager e.g. manager.scanForPeripherals(nil)
```
In order to stop observing for state changes dispose observable with 
```swift
disposable.dispose()
```