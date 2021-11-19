The [self-o-mat kits provided by x-tech UG](https://shop.self-o-mat.de/18-fotobox-bausatz) include a controller board.

The Arduino-based board 
* connects the arcade button and the LED ring to a Raspberry Pi and
* powers the screen and the Raspberry Pi and connects the on/off switch.


# Hardware

The original board is based on an Arduino Nano.

# Wiring

Here it the pinout used by the firmware:

| Pin | Function          | Connection                                                                                  |
|-----|-------------------|---------------------------------------------------------------------------------------------|
| 4   | NeoPixel data pin | To NeoPixel data input                                                                      |
| 2   | Trigger Button    | Connect trigger button with a pull-up resistor                                              |
| 3   | ON/OFF Switch     | Connect ON/OFF switch with a pull-up resistor. If not needed, pull to 5V                    |
| 8   | POWER             | Can be used to control PC/screen power. Connect PC/screen via relay or leave open if unused |

# Firmware

The firmware is located in [./Arduino](https://github.com/xtech/self-o-mat/tree/master/Arduino).
