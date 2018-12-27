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
This schematic has a few liberties taken, since TinkerCAD does not have an LED matrix OR joystick to choose from its circuit simulator.  Please pretend that the four red LEDs are an LED matrix, and that the two potentiometers are a joystick.  The wiring is somewhat different in the actual project, since I'm using a protoshield to connect everything together (as recommended by Professor Andy).  The protoshield has another line of ground and 5V pins to connect to, which significantly cleaned up the final wiring.

![UNO on mounting board.](https://i.imgur.com/OhJXcABm.jpg)

![Arduino UNO without protoshield.](https://i.imgur.com/6uswiKMm.jpg) 
 
You can see the initial planning of the wiring here.  The wires in this image connect to the joystick, which was the first part of my project I decided to tackle.  As it turns out, connecting the desired inputs and outputs from the joystick to the random arrow directions was by far the trickiest part of the project.  The main goals I wanted to achieve with the joystick were conceptually straightforward: I wanted the users to push the joystick in the direction chosen by the program, and have that input read as a "matching" (good!) or "not matching" (bad!) input.  The coding for this part was more difficult than its deceptively simple setup.

![Tinkersphere haul](https://i.imgur.com/7bPKlOrm.jpg)

Above is part of my haul from Tinkersphere!  After I got the code for random arrow directions squared away and linked the joystick, I was ready to move onto the next part: connecting it all to the LED matrix.  I knew presentation was important for this project, so I bought a small project box and board to mount my UNO and matrix on.  As you can see in the above picture, the protoboard also came with a mini breadboard which proved helpful when connecting the LED matrix to the UNO.  I went back and forth with whether or not I wanted to solder the LED matrix to the protoboard, but I thought it would be better for gameplay to have the joystick, UNO, and matrix spread out somewhat.  I thought it all filled the mounting board better, and that the blinking lights from the UNO would visually conflict with the matrix less.

![The mount board.](https://i.imgur.com/B2tHq61m.jpg)

![All of the stuff in the project box.](https://i.imgur.com/NQLcZZ5m.jpg)

I had to install a lot of libraries to find the one that would give me the results I wanted.  A few third party LED libraries, like LEDControl, gave me weird patterns with my matrix.  You can see the first run of this test code in the video linked below, "LED First Demo."  However, Professor Andy was kind enough to lend me his own LED matrix, [which is compatible with Adafruit's I2C library.](https://learn.adafruit.com/adafruit-led-backpack/bi-color-8x8-matrix)  Once I was using a better-recognized (and probably more up-to-date) library, the demos for the matrix ran without an issue.  Using an online byte array generator, I drew the arrows I wanted to have for the matrix and copied the corresponding code from the website (thought I bookmarked it, but I'll link as soon as I find it).  With Professor Andy's help, I merged the LED code with the joystick code to get the gameplay demo linked below, "Gameplay Demo With Music."

## Video Demos & Links
[FINAL PROJECT CODE](https://gist.github.com/sdaless/37e5f19c42609c7da568c773657d8ed6)

[LED First Demo](https://youtu.be/1i9OVW6RQOM)

[LED Demo With Arrows](https://youtu.be/2D5j6HWCMsA)

[Gameplay Demo With Music](https://youtu.be/sIciwkI6G0o)

## Issues
There were several issues over the course of the project, and a lot of things I really wanted to implement but unfortunately was not able to.  As an example, I really wanted to make the project more responsive.  There were several tutorials/libraries I saw where developers made LED lights blink depending on the frequency of sound in music, which I thought would be great for having my matrix display its arrows to the beat/bass of a song.  Adafruit's tutorial for music visualization mentioned the ELM-ChaN ffft library in particular, which would have been my first step towards responsiveness for this project. 

Additionally, the gameplay of the project isn't... perfect.  Arduino DOES select direction randomly, but unfortunately, it can end up selecting the same direction twice.  This in of itself isn't a problem, but it becomes an issue when the arrows on the LED display smoothly lead into one another.  As a result, users can't tell when the Arduino selects a direction twice because the corresponding arrow just stays static on the screen.  The Arduino, however, is expecting two gestures from the user, and subsequently "strikes" them for not performing the action twice.  

The joystick gestures themselves are tricky as well.  Users have to react quickly and hold the joystick a little longer than they may be accustomed to in order for the program to accept their input; hitting the selected direction and returning the joystick to the center position immediately afterwards will not be recognized as a valid input.  This is most likely due to the delay time on reading the input, or something related to it.  However, this drawback has an unexpected benefit: if users push the joystick in the wrong direction, but quickly correct themselves, they can still get the program to consider their input a "match."

## Takeaways
Dance Bop was not the game I originally envisioned, but I'm happy I managed to get a simple, working interaction between my project and a user.  Knowing what I know now, I would find ways to make the code more elegant if I had to do it over.  The code itself felt rather unwieldy the farther I got into the project's development, but I think that was primarily because I was commenting out code and keeping it in the file.  As a result, the code was somewhat difficult to read, but I made a point to trim it before posting it here to present the cleanest version possible.  

Additionally, since I would like to continue working on this project after this class, I would really like to see my project function on the scope I originally planned for it to.  As such, I would like to see it developed into a musically integrated, two player game with different levels of difficulty.  I imagine that expanding the project should be less tricky than its initial development since I would be working off of existing code.

That's all, folks!  Hope you all enjoyed my project.  
