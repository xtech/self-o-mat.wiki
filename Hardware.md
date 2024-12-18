# Hardware platform

## Computers

* The self-o-mat software typically runs on Raspberry Pi 3 B+ and on Raspberry Pi 4 single board computers; the operating system and software applications are stored on an SD card
  * The [self-o-mat kits provided by x-tech UG](https://shop.self-o-mat.de/18-fotobox-bausatz) are based on them. SD card images for the base installation are provided under https://help.self-o-mat.de/books/downloads-anleitungen-fotobox-software/page/fotobox-software.


## Screens

* [self-o-mat kits provided by x-tech UG](https://shop.self-o-mat.de/18-fotobox-bausatz) use an 10.1" IPS Panel with a resolution of 1280 x 800 pixels
* @maehw also uses an 10.1" screen with a resolution of 1280 × 800 (by Waveshare); it connects via HDMI and also provides capacitive touch; the touch screen functionality is provided as USB HMI device but should be deactivated (for now)


## Controller board

* Either use the controller board contained in the [self-o-mat kits provided by x-tech UG](https://shop.self-o-mat.de/18-fotobox-bausatz)or a DIY solution
  * Connects the arcade button and the LED ring to a Raspberry Pi
  * Powers the screen and the Raspberry Pi and connects the on/off switch
  * has its own wiki page: [Controller board](https://github.com/xtech/self-o-mat/wiki/Controller-board)


## Optional accessories

* Arcade button (trigger)
* On/off switch
* LED ring (to show countdown)
* Power supplies
* Cables


# Cameras

A list of cameras that have successfully been tested with self-o-mat usage has been started in the git repository's [README.md](https://github.com/xtech/self-o-mat/blob/master/README.md) file. The list of supported cameras can be continued here.


# Printers

Printers are managed and configured by [CUPS](../Configuration#cups).

## Canon SELPHY CP-1300

The Canon SELPHY CP-1300 has been recommended on the [x-tech self-o-mat help pages](https://help.self-o-mat.de/books/1---vor-dem-kauf-der-fotobox/page/kaufempfehlung-kamera-blitz-drucker-f%C3%BCr-die-fotobox). It is a consumer grade photo printer which costs about 130 €.

## Canon SELPHY CP-1200

The Canon SELPHY CP-1200 is another consumer grade photo printer which costs about 130 €. The CP-1300 and the CP-1200 should be very similar. The CP-1300 has a bigger display and a different menu design.

Make sure to select the correct media size and *landscape orientation*: `Hagaki (100x148mm / 3.94"x5.83")` (from Japanese for 'postcard') is typically the size of the photo paper; otherwise scaling effects may take place. Printing might otherwise take longer and yield unexpected results!

The page orientation can be set to landscape in the printer job options:

![printer-list-selection](https://github.com/user-attachments/assets/253fdd3b-eaad-41df-8c1e-a504213fbfc5)
![printer-options](https://github.com/user-attachments/assets/162707fb-b33c-4826-83e1-01fc91c2a6fb)
![printer-job-options](https://github.com/user-attachments/assets/387ab566-ded6-4737-94a6-75a6b93c6f73)


## Mitsubishi Electric CP-D70DW

The Mitsubishi Electric CP-D70DW has been recommended on the [x-tech self-o-mat help pages](https://help.self-o-mat.de/books/1---vor-dem-kauf-der-fotobox/page/kaufempfehlung-kamera-blitz-drucker-f%C3%BCr-die-fotobox). It is a professional grade photo printer which costs about 1000 €.