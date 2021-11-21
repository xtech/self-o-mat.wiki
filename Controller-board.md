The [self-o-mat kits provided by x-tech UG](https://shop.self-o-mat.de/18-fotobox-bausatz) include a controller board.

The Arduino-based board 
* connects the arcade button and the LED ring to a Raspberry Pi and
* powers the screen and the Raspberry Pi and connects the on/off switch.

The communication interface betwenn the Arduino and the Raspberry Pi is a serial interface.


# Hardware

The original board is based on an Arduino Nano.

# Wiring

Here it the pinout used by the firmware:

| Pin | Alias        | Function          | Input/Output | Connection                                                             |
|-----|--------------|-------------------|--------|------------------------------------------------------------------------------|
| 4   | `PIN_LED`    | NeoPixel data pin | Output | To NeoPixel data input                                                       |
| 2   | `PIN_BUTTON` | Trigger Button    | Input  | Connect trigger button with a pull-up resistor                               |
| 3   | `PIN_SWITCH` | ON/OFF Switch     | Input  | Connect ON/OFF switch with a pull-up resistor. If not needed, connect to GND for always enabled.     |
| 8   | `PIN_ON`     | POWER             | Output | Can be used to control PC/screen power. Connect PC/screen via relay or leave open if unused |
| ?   | `PIN_FLASH_CAM_TRIGGER` | Camera flash trigger | Input  | Flash trigger from camera (probably only for older revisions)  |
| ?   | `PIN_FLASH_ON` | Flash enable signal | Output | GPIO pin to switch on Flash on custom PCB (probably only for older revisions) |

The pin definitions can be found in [*globals.h*](https://github.com/xtech/self-o-mat/blob/master/Arduino/SelfomatController/globals.h).

**Please take care when changing these as there may be dependencies on PCBs/hard-wiring!**

*Wiring TBC*


# Serial interface

## Serial protocol

The communication between the Arduino and the Raspberry Pi is encoded with [Consistent Overhead Byte Stuffing (COBS)](https://en.wikipedia.org/wiki/Consistent_Overhead_Byte_Stuffing). The null/zero byte (`0x00`) cannot be used as delimiter because of issues with the boot loader. This is why the space character (`0x20`) has been chosen. For packet decoding and encoding the [PacketSerial Arduino library](https://www.arduino.cc/reference/en/libraries/packetserial/) is used.

## Serial commands

* identification: send "\2i ", expect 'b' as response
* heartbeat: send '.'
* signal picture taken: send 'k'
* trigger flash: '#'
* signal update mode: 'f'
* signal print in progress: 'p'
* signal agreement is shown: 'a'
* enable/disable stress test: send 'S'/'s' (not supported by firmware, is it?)
* signal remote trigger: 't'
* query settings from board: send '?', expect settings as response
* move LED ring light offset to the right: send '>'
* move LED ring light offset to the left: send '<'



# Firmware

The firmware is located in [./Arduino](https://github.com/xtech/self-o-mat/tree/master/Arduino).

The firmware basically implements a finite state machine. It reacts on different inputs (button press, ON/OFF switch level, the camera's flash trigger, inputs via the serial interface) and controls different outputs (mainly the LED ring light, an optional PCB flash, replies via the serial interface).

## State machine

<img src="https://user-images.githubusercontent.com/6305922/142733340-9b46c9a4-0e6c-4ec0-b98c-6f3d92d67f7c.png" width="600px">

*(Note: The state diagram is WIP; it is documented as PlantUML diagram and will be part of the repository.)*


## Building the firmware

In order to build the Arduino sketch, an installation of the Arduino IDE is required.

### Known issues

Building the Arduino sketch yields the following error message:

```
globals.h:4:10: fatal error: Adafruit_NeoPixel.h: No such file or directory
 #include <Adafruit_NeoPixel.h>
          ^~~~~~~~~~~~~~~~~~~~~
compilation terminated.
exit status 1

Adafruit_NeoPixel.h: No such file or directory
```

You forgot to add the Adafruit NeoPixel library. Select *Tools > Manage Libraries...* from the menu. Search for "Adafruit NeoPixel", select the correct library and click the *Install* button.

<img src="https://user-images.githubusercontent.com/6305922/142622409-9dab67cb-6173-448d-a609-1b4ad0ffc31d.png" width="600px">


Building the Arduino sketch yields the following error message:

```
BusyState.cpp:4:10: fatal error: PinChangeInterrupt.h: No such file or directory
 #include "PinChangeInterrupt.h"
          ^~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
exit status 1
PinChangeInterrupt.h: No such file or directory
```

You forgot to add the PinChangeInterrupt library by NicoHood. Select *Tools > Manage Libraries...* from the menu. Search for "PinChangeInterrupt", select the correct library and click the *Install* button.

<a href="https://user-images.githubusercontent.com/6305922/142622969-5f1d2ddc-01fa-4bed-91ba-2305b275ebd3.png" width="600px">

