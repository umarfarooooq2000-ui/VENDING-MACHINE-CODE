# VENDING-MACHINE-CODE
 ESP32-based vending machine belt controller that operates tray and slot outputs, accepts dispensing commands over serial, and uses an IR sensor to detect dispensed items.
# Vending Machine Belt Mechanism (ESP32)

ESP32 firmware for controlling a vending machine with six tray belts and six slot motors. The controller receives dispensing commands through USB serial, Serial2, or Bluetooth Serial, and uses an IR sensor to detect dispensed items.

## Features

- Controls six tray belts and six slot motors
- Supports Bluetooth device name: `ITS_VENDING_1`
- USB serial: 9600 baud
- Serial2: 115200 baud
- Supports single-slot dispensing
- Supports custom multi-slot dispensing
- Uses an IR sensor for dispensing detection
- Includes dispense timeout handling
- Sends status and debug messages over USB serial

## Hardware Pinout

| Function | ESP32 GPIO |
|---|---:|
| Tray 1 | 35 |
| Tray 2 | 25 |
| Tray 3 | 26 |
| Tray 4 | 27 |
| Tray 5 | 34 |
| Tray 6 | 13 |
| Slot 1 | 23 |
| Slot 2 | 22 |
| Slot 3 | 21 |
| Slot 4 | 19 |
| Slot 5 | 18 |
| Slot 6 | 2 |
| IR Sensor | 12 |

Use suitable motor drivers and protection components. Do not connect motors directly to ESP32 GPIO pins.

## Command Format

Commands use the format:

```text
*<tray><slot-group>#
```

A tray is identified by a letter from `A` to `E`, and the slot or slot group is identified by a number.

Examples:

- `*A1#`
- `*B3#`
- `*C6#`
- `*E4#`

A percentage command can stop the dispensing process:

```text
%Z#
```

## Single-Slot Control

By default, each command can control one tray and one slot.

For example:

- `*A1#` activates Tray A and Slot 1.
- `*A2#` activates Tray A and Slot 2.
- `*B3#` activates Tray B and Slot 3.
- `*E6#` activates Tray E and Slot 6.

Bluetooth control currently follows this single-slot method:

```text
*<tray><slot>#
```

The firmware converts the tray letter into a tray array index and the slot number into a slot array index.

## Multi-Slot Control

One command can also be mapped to control two or more slots at the same time.

For example:

- `*A1#` can activate Tray A and Slots 1 and 2.
- `*A2#` can activate Tray A and Slots 3, 4, and 5.
- `*B1#` can activate Tray B and Slots 1, 2, and 3.
- `*E4#` can activate Tray E and any configured slot group.

Multi-slot operation is implemented by changing the `checkData()` function. Multiple calls to `dispence()` can be executed for the same command:

```cpp
else if (data == "A1") {
  dispence(0, 0); // Tray A, Slot 1
  dispence(0, 1); // Tray A, Slot 2
}
```

For three slots:

```cpp
else if (data == "B1") {
  dispence(1, 0); // Tray B, Slot 1
  dispence(1, 1); // Tray B, Slot 2
  dispence(1, 2); // Tray B, Slot 3
}
```

Only one multi-slot mapping should be assigned to each command. For example, `*A1#` cannot simultaneously mean “single Slot 1” and “Slots 1 and 2” unless the firmware is given a separate mode or command format.

## Command Range

The command range is from `*A1#` to `*E6#`.

Each command can be mapped to a tray, a slot, or a configured group of slots.

Example mapping:

| Command | Example behavior |
|---|---|
| `*A1#` | Tray A, Slot 1 or configured slot group |
| `*A2#` | Tray A, Slot 2 or configured slot group |
| `*B1#` | Tray B, Slot 1 or configured slot group |
| `*C3#` | Tray C, Slot 3 or configured slot group |
| `*D5#` | Tray D, Slot 5 or configured slot group |
| `*E6#` | Tray E, Slot 6 or configured slot group |
| `%Z#` | Halt all tray and slot outputs |

The available command behavior depends on the mappings defined in `checkData()` and `processBTData()`.

## Motor Timing

Motor timing is controlled using constants in the sketch:

```cpp
#define DISPENCE_TIMEOUT  200
#define MIN_TIMEOUT       900
```

- `DISPENCE_TIMEOUT` controls how long the controller waits before reporting a dispense timeout.
- `MIN_TIMEOUT` controls the minimum time that must pass before the IR sensor can confirm dispensing.

These values are in milliseconds.

For example:

```cpp
#define DISPENCE_TIMEOUT  500
#define MIN_TIMEOUT       1500
```

`DISPENCE_TIMEOUT` should be greater than `MIN_TIMEOUT` or appropriately coordinated with it. In the current firmware, the 200 ms timeout occurs before the 900 ms IR threshold, so adjust these values when calibrating the hardware.

The motor output timing can also be adjusted by changing motor activation and halt logic:

```cpp
digitalWrite(trayPins[tray], HIGH);
digitalWrite(slotPins[slot], LOW);
```

A halt or timeout turns the tray output LOW and the slot output HIGH.

## IR Sensor Timing

The IR sensor is connected to GPIO 12 with internal pull-up enabled.

```cpp
#define IR_SENSOR   12
```

The sensor check is performed continuously in `loop()`:

```cpp
checkSensor();
```

Sensor timing can be adjusted using `MIN_TIMEOUT`:

```cpp
if (disActive &&
    SENSOR_DETECT &&
    millis() - disUpdateMillis > MIN_TIMEOUT) {
  haltDispence();
}
```

The `MIN_TIMEOUT` value prevents the controller from accepting an IR reading immediately after starting the dispense process.

`SENSOR_DETECT` is defined as:

```cpp
#define SENSOR_DETECT digitalRead(IR_SENSOR)
```

A successful reading can trigger `%Z#`, while a timeout can trigger `*ERROR#` and halt all motors.

## Status Messages

| Message | Meaning |
|---|---|
| `*SUCCESS#` | Dispensing succeeded |
| `*ERROR#` | Dispensing timed out |
| `%Z#` | Stop dispensing |

## Serial Settings

- USB Serial: `9600` baud
- Serial2: `115200` baud
- Bluetooth Serial: `ITS_VENDING_1`

USB serial commands are forwarded to Serial2. Serial2 commands are processed by `checkData()`.

## Uploading

1. Install the Arduino ESP32 board package.
2. Open the `.ino` file in Arduino IDE.
3. Select the appropriate ESP32 board and COM port.
4. Verify all tray, slot, IR sensor, and motor-driver connections.
5. Upload the sketch.
6. Open the serial monitor at 9600 baud.
7. Test all motors without products before normal operation.

## Testing and Safety

- Test each tray and slot separately first.
- Test multi-slot commands before adding products.
- Do not connect motor loads directly to ESP32 GPIO pins.
- Verify motor polarity and motor-driver enable logic.
- Make sure the IR sensor is correctly aligned and triggered by a dispensed item.
- Adjust `DISPENCE_TIMEOUT` and `MIN_TIMEOUT` for the actual belt and motor response.
- Use `%Z#` to halt dispensing during testing.
