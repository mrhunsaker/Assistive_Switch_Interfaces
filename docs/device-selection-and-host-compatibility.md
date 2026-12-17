# Device selection and host compatibility

This page compares the three firmware variants in this repository. It is a configuration aid, not a clinical recommendation or a certification of electrical, wireless, or assistive-technology safety.

## Device comparison

| Variant | Physical inputs | HID output | Best-matched use case |
|---|---|---|---|
| `BLE_ADAPTIVE_SWITCH_EXPANDED_SCAFFOLD` | 6 capacitive touch, 1 proximity, 4 mechanical | F1–F6, F8–F12 | Multiple independently addressable input types |
| `BLE_3_SWITCH_INTERFACE` | 3 mechanical momentary switches | Left Arrow, Enter, Right Arrow | Directional navigation and selection with three discrete switches |
| `BLE_3_TOUCH_INTERFACE` | 3 TTP223 capacitive touch sensors | Left Arrow, Enter, Right Arrow | Three touch-activated directional/selection inputs |

The 3-switch and 3-touch variants share the same logical key mapping but differ in the physical activation method. The expanded scaffold exposes more distinct keys and sensor types. Choose based on the intended access task, the person's reliable movement, mounting constraints, and the host's switch-scanning configuration—not simply the number of available inputs.

## Input and wiring distinctions

### Three mechanical switches

The documented 3-switch build uses GPIO 4, 5, and 6 for left, middle, and right. Each normally-open switch connects between its GPIO and ground; firmware uses `INPUT_PULLUP`. The middle switch sends Enter; the outer switches send the corresponding arrow keys.

### Three touch sensors

The 3-touch variant uses TTP223 modules. The sensor outputs are read as digital inputs; verify the exact board revision and output polarity before wiring. Do not assume its pinout from the 3-switch variant.

### Expanded scaffold

The expanded device combines six TTP223 touch inputs, one supported I²C proximity sensor, and four mechanical switch inputs. Mechanical switches use pull-ups and close to ground; TTP223 outputs are read directly. The proximity sensor and I²C wiring must match the specific sensor module and firmware configuration.

Always use the selected variant's build guide and source pin definitions as the wiring authority. Do not transplant a pin map from one variant to another.

## Host operating-system compatibility

| Host | Expanded scaffold | Three-switch / three-touch |
|---|---|---|
| iOS / iPadOS Switch Control | Documented as verified | Expected; verify on the target device |
| Android Switch Access | Documented as verified; Nokia G100 / Android 12 specifically noted | Expected; verify on the target device |
| Windows, macOS, Linux | Documented as verified for expanded scaffold | Expected as standard BLE keyboard input |
| ChromeOS | Anticipated in expanded-scaffold guide | Not established by the project documentation |

“Expected” means the firmware presents a standard BLE HID keyboard and is not the same as a completed compatibility test. Host behavior can vary by OS version, Bluetooth adapter, accessibility settings, and key assignment UI.

## Host configuration workflow

1. Flash the firmware that matches the physical assembly.
2. Confirm the device advertises and pairs as a Bluetooth keyboard.
3. In the operating system's accessibility settings, enable Switch Control (Apple platforms) or Switch Access (Android).
4. Add or identify the received HID key for each physical input.
5. Assign each key to the intended scan, select, or navigation action.
6. Test each input independently, then test simultaneous activation, held activation, release, disconnect, and reconnect.
7. Repeat the test after changing host settings, firmware, or mounting.

The firmware sends keyboard events; the host operating system controls how those events are interpreted by its accessibility feature. The same key may have different default behavior in different applications.

## Practical selection checklist

- Can the user activate the input consistently without fatigue or unintended neighboring activations?
- Is touch, proximity, or mechanical movement the most reliable activation method?
- Can the switch or sensor be mounted without obstructing movement or creating pressure/injury risk?
- Is the activation threshold appropriate for the user's movement and the sensor's behavior?
- Does the user need three directional/selection events or many separately addressable events?
- Can staff support charging, pairing, cleaning, troubleshooting, and replacement?
- Has the exact target host and accessibility configuration been tested?

## Electrical and deployment cautions

Use the correct voltage and interface for each sensor module; do not connect an unknown sensor output directly to an ESP32-S3 GPIO. Inspect for shorts, exposed conductors, strain on wires, sharp enclosure edges, battery damage, and heat before use. The README pins the Arduino-ESP32 board package and library versions; use those documented versions rather than assuming newer major versions are compatible.

Test the finished enclosure and mounting arrangement with the intended user and qualified support personnel. The project documentation does not constitute a medical-device approval, electrical safety certification, or individualized clinical assessment.
