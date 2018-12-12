# THE LIE DETECTOR

## Ask your friends questions with _THE LIE DETECTOR_ **

My current and final project **THE LIE DETECTOR. **

My project is called THE LIE DETECTOR, and while it is not a polygraph in all definitions, as the polygraph has more considerable amount of input, my detector takes in your pulse, displays it via the Serial Plotter, similar to a polygraph, as well as depicts your pulse via an LED light as well as a buzzer.

Here is a video of the entire process as well as the final version:
https://youtu.be/FfrvDUGfWlc

Here is a link to the code:
https://gist.github.com/tanveeralam1/d4e934fc384dcedbb2e6cef625480af9

Link to the basic wiring:
https://cdn.shopify.com/s/files/1/0100/6632/files/PulseSensor_Speaker_bb_61a0333f-e868-4123-961d-7456a31fa928_1024x1024.png?v=1510863829
***

## Materials
* Pulse Sensor
* Breadboard
* Buzzer or 80 Ohm Speaker
* Resistors
* Soldering or Electric Tape
* Wire Strippers
* Box for Enclosure and Related Materials (Tape, etc)


***
## Process

I was mainly inspired by watching a lot of crime tv shows to make a lie detector, but also I remembered a TV Show, where individuals were asked questions by friends, and were checked by a lie detector, so I thought having an Arduino powered simple version of a lie detector could be used in a fun, novel setting. 

The process is seen in the video, but I started off creating the initial prototype and working with the code to make adjustments on the prototype, I knew I would be placing the breadboard and Arduino into a box of some kind, so making the prototype work as required was essential. First, following some diagrams, I wired the buzzers and an LED light to the breadboard, while setting up the pulse sensor.

To use the pulse sensor, I had to read some documentation about the libraries, and the different functions, and I spent a significant portion of time understanding how the data was collected, and what the sample project functions allowed you to do. I realized I would need to allow for the data to be plotted on the Serial Plotter, for which there were directions, but then that data was different from the algorithm that would detect the data and convert it into the measurement that the buzzer would use.

At first, I was coordinating the buzzer with the LED light, but both of these are actually relying on different inputs.

Some of the decision challenges were understanding how the actual data of the pulse sensor was being compiled, from the given library functions, and what relevant outputs I could show. The serial plotting was essential as to show the familiar drawing of a heartbeat, but then I also questioned besides sound, what other outputs would be necessary. If the material was affordable, I would have opted for some bigger display of a heartbeat visualization, where more lights and voltage would be necessary, and perhaps even a more stronger micro-controller.

Here is some documentation I read:
https://github.com/WorldFamousElectronics/PulseSensorPlayground
https://www.eecs.yorku.ca/~jr/res/m/MD/PulseSensor.pdf


***

### Conclusions






***
<script src="https://gist.github.com/tanveeralam1/d4e934fc384dcedbb2e6cef625480af9.js"></script>


