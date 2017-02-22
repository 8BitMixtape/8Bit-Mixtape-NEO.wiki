## Controlling the NEO-pixels

### Conflicts of timers from these libraries?

hmmmm? how are these libs to communicate with the neo-pixel in conflict with the other key-libraries to create sound, keep the timing correct for decent techno-mucke 130BPM forever? sequencers?

What is more important? Cool LEDs or good sound?

### FastLED

other library for controlling the Neo-pixels \(also known as WS2812B\)

* [https://github.com/FastLED/FastLED](https://github.com/FastLED/FastLED)

We might need to rewrite them to comine it with the sound-generation library. it's all about timing!

doesnt work on CocoMake7 \(yet\)

### Adafruit library

works ok...

[https://github.com/adafruit/Adafruit\\_NeoPixel](https://github.com/adafruit/Adafruit\_NeoPixel)

## Making Sound

### the\_synth by illutron and dzl

[https://github.com/dzlonline/the\\_synth](https://github.com/dzlonline/the\_synth)

### CocoSynth

adapted from illutron to work \(only\) on attiny85/84.

[https://github.com/CocoMake7Addons/CocoSynth](https://github.com/CocoMake7Addons/CocoSynth)

uses PB0 \(OCR0\) so some timers are disabled, but delay and millis was recoded into the CocoSynth library. timing not always so precise. also some issues with the analogRead. on the Attiny85 seems ADC is also turned off, but can be turned back on in the code.

> \#include &lt;core\_adc.h&gt;
>
> //override arduino main function
>
> //make timer and pwm available for CocoSynth
>
> int main\(void\)
>
> {
>
>     //disable millis & pwm
>
>     //init\(\);
>
>     //enable analogRead
>
>     ADC\_PrescalerSelect\( ADC\_ARDUINO\_PRESCALER \);
>
>     ADC\_Enable\(\);
>
>     setup\(\);
>
>     for \(;;\)
>
>         loop\(\);
>
>     return 0;
>
> }

### Chris the\_synth

added attiny85 support to fork from illutron's library. uses only 1 timer on PB1 \(for attiny85\)

[https://github.com/ChrisMicro/the\_synth](https://github.com/ChrisMicro/the\_synth)



### one-liners

usually we used OCR0, but could be easy to change. DONE!

## Other libraries to think about

### coconuts?

can we use it together with the touch library?

### Baby?

have the attiny as a midi-device?

