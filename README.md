# rp2040-macropad-sleep

Sleep functionality for [Adafruit Macropad RP2040](https://www.adafruit.com/product/5128?srsltid=AY6E961ajxFQkns76kX_2LauUC5XHlN4ymS8uuEisriHLsiJaLf25O6I) on CP10 without the need for a wrapper

A modification of the Adafruit (Phil Burgess) Macropad 2040 launcher python code that allows screen off functionality to prevent OLED burn in on the latest CP10 codebase.

- Doesn't need a wrapper - all done in code.py
- Blanks the display and turns the lights out on the keys
- Wakes from any input, keys or encoder, but doesn't register that input event on the host the macropod is attached to, only the next input after wake is registered

The amount of time you want the Macropod to sleep after is defined by "OLED_SLEEP_TIMEOUT = 5 * 60" where the 5 is the time in minutes at which sleep occurs.

Keep all of your existing code as is, always make a backup of your original code.py.
