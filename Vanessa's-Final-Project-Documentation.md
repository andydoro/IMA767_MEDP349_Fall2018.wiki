### Final Documentation: Interactive Poetry Book

## Idea:
My original idea was to make an interactive poetry book, where a user could interact with pages of a book by pressing buttons to make sounds, LEDs light up, and more. This concept came from two sources: one was my own artwork and experience and the other was a designer.

I have been poet for most of my life, so it makes sense that for a while, I experimented with different mediums of art to change a viewer’s experience of my words. These include primarily a mix of video art and performance art with varying degrees of success. Creating a spin on the classic book form like I intended to do for this interactive book project was an exciting endeavor to further play with showing my written work in a different way. 

I stumbled upon an interactive book by a designer, Ariel Cotton, while researching ideas for this project. She created 3 different interactive books that I aspired to emulate in functionality. [My original proposal](https://github.com/andydoro/IMA767_MEDP349_Fall2018/wiki/Vanessa's-Final-Project-Proposal) has a longer dissection of my thoughts on her books.


## General process:
I started with an idea of what interactions I wanted for each page. I created a few drawings, which were featured on a previous [Update](https://github.com/andydoro/IMA767_MEDP349_Fall2018/wiki/Vanessa's-Final-Project-Update-1) for this project.

The two pages that I was actually able to turn into interactions were:

[LED](https://www.youtube.com/watch?v=fYPCdL4o_MU)

[speaker](https://www.youtube.com/watch?v=jI1WLD48XmQ)

Once the concepts were ready for implementation, I chose to start with the simplest interaction: one blinking LED light.

I started with some copper tape, which I hadn’t used prior. I used numerous tutorials to attempt to turn the LED on and off, but I was not very satisfied with the overall feel of the equipment. I could not always get the LED to light up, there had to be enough pressure applied on top of my switch. Out of frustration, I gave up, instead opting to depend on wires with the thin, small Adafruit Trinket microcontroller.

I purchased my Adafruit Trinket and got to work. What I found easiest to do was that I would first create the system on my breadboard with Arduino Uno then switch out the Uno for the Trinket and adjust my code and wiring for the Trinket microcontroller. This interaction was relatively simple. My final product only lit up one LED, but the original idea was to do 3 x's made up of LED lights. This was an overwhelming amount of wiring and soldering, so I downgraded to a more simple interaction than the plan.

[Original idea](https://www.youtube.com/watch?v=FdV87djlX0I)

[Final product](https://www.youtube.com/watch?v=fYPCdL4o_MU)

Next, I moved onto the vibrating motor interaction. I used [this tutorial](http://www.learningaboutelectronics.com/Articles/Vibration-motor-circuit.php) and an[Adafruit DC Motor tutorial](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors/breadboard-layout) to help me with my wiring. My code was simple.

Lastly, I worked on a mini speaker interaction. My original idea was to have the user press a button, which activated a sound- one that’s quite unpleasant to hear. They would be prompted to consider what would happen if they pressed the button twice, three times, ten times, a hundred, and if they think anything will change. I wanted to put a different a sound on the seventh click in a row and the tenth, one that was pleasant. However, I had enough trouble with the assembly and soldering as it was. I used [the Adafruit tutorial on button pressing](https://learn.adafruit.com/experimenters-guide-for-metro/circ07-wiring) to wire my button correctly.


## Wiring:
This was the most difficult part for me, especially as someone who hadn’t done any soldering before the project. Just assembling and soldering proved to be the most overwhelming part of the work.

I suppose my circuits alone were easy enough, but having to attach my LEDs, perfboards, microcontrollers, and wires around paper was tricky. 

Here are some pictures of my perfboards. A lot of the soldering was really bad, as I had trouble figuring out how to desolder, too.

LED light:
![](https://c2.staticflickr.com/8/7901/45510704395_48d3b9d38c_b.jpg)

The resistor on top was a mistake. One black wire is connected to ground and the green one is connected to pin 0.

Vibration motor:
![](https://c2.staticflickr.com/8/7912/45510707435_4c3fb67498_b.jpg)

![](https://c1.staticflickr.com/5/4834/45510710495_15ba039fe1_b.jpg)

[Breadboard wiring video of speaker interaction](https://www.youtube.com/watch?v=Ytr3KACaswg)

My TinkerCAD diagram of Arduino Uno button pressing wiring:
![](https://c2.staticflickr.com/8/7822/45700323354_2821fb35d9_b.jpg)

## Code: 

[See LED light code](https://github.com/vanessasun64/PHYSICAL-COMPUTING-HW/blob/master/ledforfinalprojectbook.ino)

[See speaker code](https://github.com/vanessasun64/PHYSICAL-COMPUTING-HW/blob/master/speaker.ino) – had an issue with the code. I think this is what the code is supposed to be, but the interaction kept recording button not pressed as 1. 

[See vibration motor code](https://github.com/vanessasun64/PHYSICAL-COMPUTING-HW/blob/master/blinktrinketvibration.ino.ino)

## Disappointments, Challenges, and Final Thoughts:

Honestly, I am a bit dissatisfied with the final result of the project, but perhaps I had unachievable, overly ambitious expectations, especially with the time that I was able to put into the project. In the end, I had to sacrifice a lot of the aesthetics. One important decision I made at the end messed up my presentation as well: I did not solder the tactile button to the perf board because I was unsure how to solder the metal parts to the board, as they were curved and not the same as soldering wires. This made my sound interaction a bit buggy (if the wire did not touch the copper of the perf board correctly, there was no sound). Nevertheless, it ended up working okay overall, and my final hopes were just to have a working project given the depth and multitude of my issues, which I did deliver upon, even if it was a bit far from my original vision.

# Incorrect Board
For much of the beginning of the project, I had actually been using the wrong board. I used the default “Arduino Gemma” as a board, but of course, this led to issues. At first, I was able to upload to the board multiple times- this is why I did not realize there was anything wrong. I noticed a trend in errors I would get whenever I would try to upload to my Trinket, though: the computer couldn’t find the device. Originally, I thought this might have been a microUSB issue, but I had been able to upload to the board before. I found the right installation process to download the Adafruit boards, which were different from the pre-installed boards that come with the Arduino IDE download.

# Adapting Code for the Trinket: Speaker Issues
I had to adapt the code for Arduino Uno to the Trinket in order to put in that sound interaction. This meant that the “tone(PIN, frequency, length)” code that you can use for the Arduino Uno would be different on the Trinket. However, I could not find the appropriate code change online. I found that the Adafruit Trinket does not actually have many resources and tutorials online, as it must not be used as extensively as other boards, which meant that I felt alone while attempting to figure out 

I had to settle for the bulky Arduino Uno in the back of my book to make this interaction work.

![](https://c2.staticflickr.com/8/7845/45510681285_22d7cd0453_b.jpg)

# Batteries
I bought a LiPo battery from Adafruit and two from Tinkersphere to power my three working interactions. However, they had different connectors that were too difficult for me to figure out what components to buy and how to connect them to the Trinket or Uno. I consulted [this tutorial](https://learn.adafruit.com/kaleidoscope-eyes-neopixel-led-goggles-trinket-gemma/wiring-soldering) to figure out how I would connect the battery to the Trinket, but having attached my Trinket to the perfboard and paper, this was too difficult to pursue. In the end, I had to make the decision to power my Trinket and Uno by connecting it to my computer. This was undesirable, but given this issue, I had to figure out a baseline for it to just function in general.

# The Final Insult
I had finished soldering one of my interactions: a vibrating motor disk that would vibrate every few seconds. I was particularly proud about that one because it gave a sort of shock effect to the viewer. However, one of the wires broke off, likely because the wires were thin and fragile and the vibration was rough enough to snap off the wire. This happened to all my vibration motors (either the ground or power wire came off the motors!)
![](https://c1.staticflickr.com/5/4833/45510685005_bfe7d3d3ed_b.jpg)

This issue proved to be fatal for that circuit and in the end, I wasn’t able to use it at all despite every other part of the interaction being wired properly. 

# I learned a lot throughout this project despite all my issues,
including how to solder. I learned that our projects do not always come out the way we plan and to be honest, sometimes they’re utter failures. I learned that paper and circuitry don’t mix very well together, even with new progresses in our innovations, and they’re certainly not what I want to explore more. I used a new type of Arduino for the first time and found that I absolutely hated it. I hope to explore different boards and figure out which ones I like to use the best and what projects I can make out of them. Although this project was a personal disappointment, it will serve as a motivation and a lesson for future work. 

bonus having fun content!! 
![](https://c1.staticflickr.com/5/4836/46423096951_8c51b1665d_b.jpg)
[video](https://youtu.be/jX5wZLB_ass)