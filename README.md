# Pool Pump Controller - BLE API Specification

This repository contains the Bluetooth Low Energy (BLE) API specification for the Pool Pump Controller project. The specification is shared between the ESP32 firmware and mobile applications via git submodules.

## Purpose

This API specification defines the BLE GATT service and characteristics used for WiFi configuration of the pool pump controller. By maintaining this as a separate repository, we ensure consistency between the ESP32 firmware and mobile applications.

## Structure

```
schemas/
  ble-service.schema.json    # JSON Schema defining the BLE service structure
  wifi-config.json           # Concrete WiFi configuration service definition
```

## BLE Service Specification

### Service UUID
- **UUID**: `0x00FF`
- **Name**: WiFi Configuration Service

### Characteristics

| UUID | Name | Properties | Max Length | Description |
|------|------|------------|------------|-------------|
| 0xFF01 | WiFi SSID | Read, Write | 32 bytes | WiFi network SSID |
| 0xFF02 | WiFi Password | Write | 64 bytes | WiFi network password (write-only) |
| 0xFF03 | Connection Status | Read, Notify | 1 byte | Connection status (0=disconnected, 1=connecting, 2=connected, 3=failed) |

## Usage

### In ESP32 Firmware

Add this repository as a git submodule:

```bash
cd poolPumpControl
git submodule add https://github.com/yourusername/poolPumpControl-api.git api
git submodule update --init --recursive
```

Reference the specification in your component:

```c
// The UUIDs are defined in components/bluetooth_config/bluetooth_config.h
#define WIFI_CONFIG_SERVICE_UUID    0x00FF
#define WIFI_SSID_CHAR_UUID        0xFF01
#define WIFI_PASSWORD_CHAR_UUID    0xFF02
#define WIFI_STATUS_CHAR_UUID      0xFF03
```

### In Android Application

Add this repository as a git submodule:

```bash
cd poolPumpControl-android
git submodule add https://github.com/yourusername/poolPumpControl-api.git app/src/main/assets/api
git submodule update --init --recursive
```

Parse the specification at build time or runtime to generate type-safe constants.

## Versioning

This API follows semantic versioning (SemVer). Changes to the BLE service structure are versioned to ensure compatibility:

- **Major version**: Breaking changes to the service or characteristic structure
- **Minor version**: Backward-compatible additions (new characteristics)
- **Patch version**: Documentation or clarification updates

## License

MIT License - See LICENSE file for details
