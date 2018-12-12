# The Concept
"Dance Bop" is a handheld reaction time game inspired by the likes of [Bop It!](https://en.wikipedia.org/wiki/Bop_It) and [Dance Dance Revolution](https://en.wikipedia.org/wiki/Dance_Dance_Revolution).  Players aim to accurately complete a series of directional gestures with a joystick in time to music.  The LED screen displays randomized arrows to the beat of a song.  In this demo, the song will be "Can't Knock The Hustle" by Weezer, although the program's BPM can be reconfigured to accommodate "Despacito" by Luis Fonsi.  When players successfully complete the gesture shown on the screen, the program will either give them a "match" or "strike" in the serial monitor.

## Materials Needed 
- (1) protoboard and/or protoshield
- (1) LED Matrix 1.5” 8x8 panel
    - Note that these matrices will usually need a “backpack” and some form of micro-controller.  If 
      you opt for buying a "module" LED matrix like I did, rather than just a panel, it will come with all those 
      things, you just hook it up and go!
- (1) joystick
    - You can pawn this off of your physical computing friends if needed.
- (1) project box and plastic board mount, so it looks official.
- Female header wires, although your Arduino kit/LED Matrix module will probably come with these.

It's also worth noting that I used an Arduino UNO and shield for this project, although I believe the wiring can be easily tweaked for other Arduino boards.  

## Resources Consulted
A lot of forums and materials were really helpful in making this project happen, including but not limited to:

- [Adafruit's LED BI-COLOR Backpack Tutorial](https://learn.adafruit.com/adafruit-led-backpack/bi-color-8x8-matrix)
- [Adafruit's General LED Backpack Tutorial](https://learn.adafruit.com/adafruit-led-backpack/1-2-8x8-matrix)
- [Arduino's Language Reference Text](https://www.arduino.cc/reference/en/)
- [The entirety of the Arduino forums](https://forum.arduino.cc/)
- [Song BPM Website](https://songbpm.com/weezer-can-t-knock)

And the many, many other website bookmarks I tore through trying to find the necessary libraries, syntax, functions, and information I needed to make Dance Bop. I would link them here, but a lot of the resources consulted (like music visualizer tutorials, discarded third-party LED libraries, and etc.) ended up not being used in the final product.  For brevity's sake I'll omit them here, but I'll happily link if anyone wants the whole shebang.

## Process
![Schematics](https://i.imgur.com/m4F99WT.png)
This schematic has a few liberties taken, since TinkerCAD does not have an LED matrix OR joystick to choose from its circuit simulator.  Please pretend that the four red LEDs are an LED matrix, and that the two potentiometers are a joystick.  The wiring is somewhat different in the actual project, since I'm using a protoshield to connect everything together (as recommended by Andy).  The protoshield has another line of ground and 5V pins to connect to, which significantly cleaned up the final wiring.

![Arduino UNO without protoshield.](https://i.imgur.com/6uswiKMm.jpg)  
You can see the initial planning of the wiring here.  The wires in this image connect to the joystick, which was the first part of my project I decided to tackle.  As it turns out, connecting the desired inputs and outputs from the joystick to the random arrow directions was by far the trickiest part of the project.  The main goals I wanted to achieve with the joystick were conceptually straightforward 

## Changes From First Proposal

## Issues

## Takeaways

