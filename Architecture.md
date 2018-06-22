# Architecture
Library is built on top of Apple's CoreBluetooth.
It has multiple components, that should be familiar to you:

- CentralManager
- PeripheralManager
- ScannedPeripheral
- Peripheral
- Service
- Characteristic
- Descriptor

Every one of them is backed by it's CB counterpart hidden behind layer of abstraction. We've chosen this architecture, because we believe in *testing*.