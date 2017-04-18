# Overview

![](images/boards/Collage_boards.jpg)

# Uploading new codes

## Play pre-compiled .wav files

## Using the Arduino IDE and program yourself

### Adding the Board to the Arduino IDE

Add this line to your "**Additional Board Manager URLs**" in the Preferences \(click on the little square on the right to open an editable list\):

[http://8bitmixtape.github.io/package_8bitmixtape_index.json](http://8bitmixtape.github.io/package_8bitmixtape_index.json)

![](images/instructions/8BitMixtapePackage_add.jpg)

### Examples codes

Download this whole repository and find the path to the example codes: https://github.com/8BitMixtape/8Bit-Mixtape-NEO/tree/master/Code

### Extra libraries needed

See more on https://github.com/8BitMixtape/8Bit-Mixtape-NEO/wiki/4_1-Libraries

** 8Bit Mixtape Library (under development)

https://github.com/ChrisMicro/_8Bit-Mixtape-NEO-Lib

**Adafruit library**

https://github.com/adafruit/Adafruit\_NeoPixel

# Burning the Bootloader

In case you use a fresh/new attiny, you need to upload the bootloader first, before being able to use it with the Audio-Programming.

Connect an ATTINY85 to your ISP-Programmer. Arduino as ISP works also fine.

## From Terminal
**Burn fuses:**

`avrdude -P /dev/ttyACM0 -b 19200 -c avrisp -p t85 -U efuse:w:0xfe:m -U hfuse:w:0xdd:m -U lfuse:w:0xe1:m`

**Flash Bootloader:**

`avrdude -v -pattiny85 -c avrisp -P/dev/ttyACM0 -b19200 -Uflash:w:/home/dusjagr/.arduino15/packages/8BitMixtape/hardware/avr/0.0.9/bootloaders/tinyaudioboot/AudioBootAttiny85_AudioPB3_LEDPB1.hex:i`

## From Arduino IDE

Fixed, after version 0.0.10


