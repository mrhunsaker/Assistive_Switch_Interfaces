# Assistive Switch Interfaces

Open-source Bluetooth Low Energy (BLE) switch interfaces built around ESP32-S3 boards. The firmware turns capacitive touch sensors, a proximity sensor, and mechanical switches into BLE HID keyboard inputs that can be assigned within iOS/iPadOS Switch Control and Android Switch Access.

[Source repository](https://github.com/mrhunsaker/Assistive_Switch_Interfaces) · [Project issue tracker](https://github.com/mrhunsaker/Assistive_Switch_Interfaces/issues)

## Device variants

| Firmware folder | Inputs | HID output |
|---|---|---|
| `BLE_ADAPTIVE_SWITCH_EXPANDED_SCAFFOLD/` | 6 touch sensors, 1 proximity sensor, 4 mechanical switches | F1–F6, F8, F9–F12 |
| `BLE_3_SWITCH_INTERFACE/` | 3 mechanical switches | Left Arrow, Enter, Right Arrow |
| `BLE_3_TOUCH_INTERFACE/` | 3 capacitive touch sensors | Left Arrow, Enter, Right Arrow |

Choose the firmware variant that matches the physical hardware. Wiring, pin assignments, and board settings are variant-specific; follow the selected build guide.

## Shared design and setup workflow

The firmware advertises as a BLE HID keyboard. Each input is intended to have independent debounce and edge-trigger state. An onboard RGB LED provides a visual status cue.

1. Select the device variant and read its build guide.
2. Confirm the ESP32-S3 board revision and sensor/module part numbers.
3. Assemble and inspect the wiring before applying power.
4. Install the toolchain required by that firmware.
5. Compile and flash the matching firmware.
6. Pair the device in the host operating system's Bluetooth settings.
7. Assign the received keys in Switch Control or Switch Access.
8. Test every input independently, including held and simultaneous-input conditions.

## Device selection and compatibility

- [Device selection and host compatibility](device-selection-and-host-compatibility.md) — input comparison, host-platform evidence, configuration workflow, and deployment checks.

## Accessibility and clinical setup

The firmware emits keyboard events; the host operating system determines how those events map to scanning, selection, and navigation. Configure and test host switch-access settings with the intended user. Verify sensor placement, activation force, latency, accidental activation, and reliable release behavior in the actual mounting arrangement.

The repository is released under Apache License 2.0. Review the license before redistributing modified builds.

## Device build guides

- [Expanded 11-input adaptive switch](ble-adaptive-switch-expanded-scaffold.md)
- [Three mechanical-switch interface](ble-3-switch-interface.md)
- [Three touch-sensor interface](ble-3-touch-interface.md)

For additional context, see the [repository README](https://github.com/mrhunsaker/Assistive_Switch_Interfaces/blob/main/README.md) and the district-oriented manual included in the repository.
