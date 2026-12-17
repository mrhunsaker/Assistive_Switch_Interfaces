# Assistive Switch Interfaces

Open-source Bluetooth Low Energy (BLE) switch interfaces built around ESP32-S3 boards. The firmware turns common input devices—capacitive touch sensors, a proximity sensor, and mechanical switches—into standard BLE HID keyboard inputs that can be assigned within iOS/iPadOS Switch Control and Android Switch Access.

[Source repository](https://github.com/mrhunsaker/Assistive_Switch_Interfaces) · [Project issue tracker](https://github.com/mrhunsaker/Assistive_Switch_Interfaces/issues)

## Device variants

| Firmware folder | Inputs | HID output |
|---|---|---|
| `BLE_ADAPTIVE_SWITCH_EXPANDED_SCAFFOLD/` | 6 touch sensors, 1 proximity sensor, 4 mechanical switches | F1–F6, F8, and F9–F12 |
| `BLE_3_SWITCH_INTERFACE/` | 3 mechanical switches (left, middle, right) | Left Arrow, Enter, Right Arrow |
| `BLE_3_TOUCH_INTERFACE/` | 3 capacitive touch sensors | Left Arrow, Enter, Right Arrow |

Choose the firmware variant that matches the physical hardware you intend to assemble. The project-specific pages in this documentation contain the variant-specific wiring, pinout, LED behavior, and flashing instructions.

## Shared design

Each input is intended to have independent debounce and edge-trigger state. This isolates inputs so a held or bouncing input does not suppress another input's event. The devices advertise as BLE HID keyboards; no companion application or proprietary receiver is required for normal host pairing.

An onboard RGB LED provides a visual status cue. The firmware and wiring diagrams are available for inspection and modification. The repository is released under Apache License 2.0; check the license file before redistributing modified builds.

## Build and deployment workflow

1. Select the device variant and read its specific build instructions.
2. Confirm the exact ESP32-S3 board revision and sensor/module part numbers.
3. Assemble and inspect the wiring before applying power.
4. Install the development toolchain required by that firmware (see its project page and source configuration).
5. Compile and flash the matching firmware.
6. Pair the device from the operating system's Bluetooth settings.
7. In Switch Control or Switch Access, assign the received keyboard keys to the desired actions.
8. Test every input independently, including simultaneous and held-input conditions.

Do not assume pin assignments or board settings are identical across variants. Follow the pinout for the selected folder.

## Accessibility and clinical setup

The firmware provides distinct keyboard events; the host operating system determines how those events are mapped to scanning, selection, navigation, or other actions. Configure and test the host's switch-access settings with the intended user. Verify activation force, sensor placement, latency, accidental activation, and reliable release behavior in the actual mounting arrangement.

## Project-specific instructions

- [Expanded 11-input adaptive switch](ble-adaptive-switch-expanded-scaffold.md)
- [Three mechanical switches](ble-3-switch-interface.md)
- [Three touch sensors](ble-3-touch-interface.md)

For additional background, see the repository [README](https://github.com/mrhunsaker/Assistive_Switch_Interfaces/blob/main/README.md) and the district-oriented manual included in the repository.

## Device build guides

- [Expanded adaptive switch](ble-adaptive-switch-expanded-scaffold.md)
- [Three mechanical-switch interface](ble-3-switch-interface.md)
- [Three touch-sensor interface](ble-3-touch-interface.md)
