# BLE API Implementations

This document links to the actual implementations of this BLE API specification.

## ESP32 Firmware Implementation

**Repository**: poolPumpControl  
**Component**: `components/bluetooth_config/`  
**Files**:
- `bluetooth_config.h` - Header with UUID definitions and function declarations
- `bluetooth_config.c` - BLE GATT server implementation
- `README.md` - Component documentation

**Key Features**:
- BLE GATT server with WiFi Configuration Service (UUID 0x00FF)
- Three characteristics:
  - WiFi SSID (0xFF01) - Read/Write
  - WiFi Password (0xFF02) - Write only
  - Connection Status (0xFF03) - Read/Notify
- Automatic WiFi connection on credential update
- Status notifications to mobile client

## Android Mobile App Implementation

**Repository**: poolPumpControl-android  
**Package**: `com.poolpump.controller`  
**Key Classes**:
- `ble/BleUuids.kt` - UUID definitions matching this specification
- `ble/BleManager.kt` - BLE GATT client operations
- `ble/BleScanner.kt` - Device discovery
- `models/ConnectionStatus.kt` - Status enum

**Key Features**:
- BLE device scanning and discovery
- GATT client connection management
- WiFi credential configuration
- Real-time connection status monitoring via notifications

## Usage Flow

1. **User opens Android app** → Scans for BLE devices
2. **App discovers ESP32** → Shows pool pump controller in device list
3. **User selects device** → App connects via BLE GATT
4. **User enters WiFi credentials** → App writes to SSID and Password characteristics
5. **ESP32 connects to WiFi** → Updates Status characteristic
6. **App receives notification** → Displays connection status to user

## Testing

### ESP32 Testing
```bash
# Build and flash firmware
idf.py build flash monitor

# Look for BLE advertising messages
# Test with nRF Connect mobile app or custom Android app
```

### Android App Testing
```bash
# Build and install
./gradlew installDebug

# Test BLE scanning and connection
# Verify WiFi configuration flow
# Monitor connection status updates
```

## Version Compatibility

| API Version | ESP32 Firmware | Android App |
|-------------|----------------|-------------|
| 1.0.0       | v1.0.0+        | v1.0.0+     |

## Future Extensions

Potential additions while maintaining backward compatibility:
- Device information characteristics (firmware version, hardware model)
- Network scan results (available WiFi networks)
- Pump configuration characteristics (schedule, speed settings)
- Price monitoring characteristics (current price, threshold)
