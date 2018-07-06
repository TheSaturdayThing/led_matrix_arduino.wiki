Welcome to the led_matrix_arduino wiki!

The original design is an 8x8 matrix of NeoPixel LEDs.

The current status of the project:

- Older Arduino with Ground and Data lines soldered onto
- Unknown code is on the arduino
- External power supply is missing.
- Student used a 12 volt supply to power the maxtrix and may have damaged parts of the circuit
- When trying to power the full LED matrix from the Arduino, the CPU shuts down
- When trying to power the full matrix from a +5V / 2 amp supply, the voltage drops to zero.
- Same symptoms if we disconnect the first row of 8 LEDs and try to test it
- Same results when testing the remaining 56 LEDs.


Questions:

- Need to add series data resistor and power capacitor?
- Can we verify the type/model of the LEDs used and their specs
- Is the shutdown caused by excessive power draw.
- What is causing this? Bad wiring? Bad LEDs? Insufficient power supply?
- What code is supposed to drive the LEDS?
- Where should the Arduino get its power? Can we run it and the LEDs off one large supply and still control it?
- Does it need a 10 amp supply? https://www.adafruit.com/product/658
- How to mount board inside case (use standoffs instead of velcro?)
- Why data out on arduino Pin 13; Pin 6 is used by most demo programs.
- What else??

