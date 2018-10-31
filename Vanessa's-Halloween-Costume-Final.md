# The Final Product
## What is it? What does it do?

### My Halloween costume project this year was to create a funky, pink and purple planet with stars costume. It came out only slightly different from my original vision and so far, the reception has been positive, but many people seem to interpret it as a galaxy or solar system costume. 

### Here are photos of the finished costume:
![](https://c2.staticflickr.com/2/1926/44916510074_f3278eb8bb_c.jpg)

Whole costume


![](https://c2.staticflickr.com/2/1947/44727404045_606e95cef8_z.jpg)

Closeup of the planet’s version of Jupiter’s Great Red Spot aka Arduino cover up

### Here is a video of the finished costume in all its glory: 
[https://www.youtube.com/watch?v=kksHqDXy550](https://www.youtube.com/watch?v=kksHqDXy550)

### I wouldn’t call the final product necessarily “interactive,” but it certainly has moving parts that are more pleasant to experience in person.

- - -

## How does it work?

### The [code for the Arduino to run the motor](https://github.com/vanessasun64/PHYSICAL-COMPUTING-HW/blob/master/halloweencostumemotor.ino) was from the Arduino tutorial website with my edited comments.
### Here is a photo of the circuit from the website:
![](https://c2.staticflickr.com/2/1926/45590969762_6e10e0c311.jpg)

### Attached to the motor is a simple 2 LED taped to a coin battery to mimic a spaceship moving around the planet. The Arduino is connected to a 4xAA battery holder (with batteries). The LED lights are battery powered and a set of Christmas lights that I bought at Michael’s. 

# Materials
- Arduino Uno
- Hula Hoop from NYC Discounts & Deals
- Marble dress
- Headband
- Electrical Tape
- Lights from Michael’s
- Servo Motor included in Elegoo Arduino Kit
- Wires
- 4xAA Battery Holder from Tinkersphere
- 7 AA Batteries for the Arduino and the lights


# Process
### I had a pretty good idea of the Halloween costume I wanted to make for weeks, I didn’t truly have any design inspiration, but I knew I could pull off a spacey planet/galaxy vibe from the marbled appearance of my new dress.

### Right from the beginning, I was having trouble with forming a reasonable plan to include lights in my costume. I thought of putting lights around the hula hoop, but there were a few issues with that: I discovered I was terrible at soldering and I didn’t see a reasonable way to attach the lights to the hula hoop if I just put the diodes taped with coin batteries. Without soldering, my lights would also lack any technical skill, as they wouldn’t be able to show any special pattern- they would just glow continuously.

### Here is a sample sketch of how I thought to make my costume at first: 
![](https://c2.staticflickr.com/2/1980/43712693280_5848149b2c_z.jpg)

### Upon learning about motors in physical computing class last week, I realized that might help to up the technical difficulty of my project and bring the focus off of just the lights. I thought of perhaps pushing one lighted taped diode and coin battery around the rim of the hula hoop, but I could see no conceivable way of executing that and having it attached to an Arduino (at least it was not capable with my current knowledge). 
### After researching different motors, I realized what I truly wanted was to depict an object in orbit and my original idea was only one method of doing it. I hunted for others and found [this Circuit Playground Spinning Logo tutorial on Adafruit](https://learn.adafruit.com/spinning-logo/overview), but the materials required something more basic than Arduino. I also realized that scaling a moving part to the hula hoop would be too difficult. Therefore, I thought of having something orbit my head. I used an old headband to steady the motor on my head.
### I set up the Servo Motor and it would spin around my head, but only 180 degrees (see Issues below for more details). Initially, I wanted to hang off multiple “stars” from the edge of the motor. Here’s an example of two little “stars” around my head:

[Video example with movement](https://www.youtube.com/watch?v=24str8PtBLI)

Initial headpiece setup:

![](https://c2.staticflickr.com/2/1905/44727402785_c10cec5fec.jpg)

### I figured this would be too cumbersome and heavy, so I downgraded to one lighted object, which could be a “spaceship.”

![](https://c2.staticflickr.com/2/1940/44727402385_7017ed6b47_z.jpg)

### I wrapped my lights around me and was almost done, but there was an issue of powering the motor (see Issues below for more details). I fixed this issue the next day and added the hula hoop to complete the look.

# Issues:
## 1) Motor turning 180 degrees:
### You can bet I assumed my issue was a software/programming issue when I tried to get my motor to sweep 360 degrees and it refused. I changed a lot of parts in my code to attempt the action, which only made the problem worse, as my motor start to make increasingly bizarre movements. Finally, I took down the motor and realized it simply didn’t turn all 360. Hardware issue. I kept the 180 degrees in the code after that.

## 2) Powering the Arduino:
### I thought that a 9V battery would do the trick to power my motor. However, my motor made jerky movements after a few seconds of the battery powering the motor properly. I found that the motor would work correctly, though, when the Arduino was powered with my laptop. Technically, as long as I had it plugged into my laptop, then it would work fine. However, the laptop became a cumbersome part of the costume because I certainly did NOT want to try to conceal it on my body. 

[Video while carrying my bag with my laptop. UGH. A total costume ruiner! Doesn't match the costume at all!](https://www.youtube.com/watch?v=beQupI4cKhQ)

### Online, many people in forums suggested a 4xAA battery holder instead, but I was hesitant to spend more money on supplies. Ultimately, after posting the Issue on our class forum, I decided to get the battery holder regardless and the motor worked perfectly.

![](https://c2.staticflickr.com/2/1959/44916510634_5f85945779_z.jpg)

# Conclusion
### I’m extremely happy with the result! I think there would have only been space to improve if I had more time and I would not know exactly what to add, but it came out well. I was able to fix my issues and covered up the visual interruption of my Arduino with a fitting drawing at the last minute. 

