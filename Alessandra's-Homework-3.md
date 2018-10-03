# Programming Assignment
[Link to code!!](https://github.com/avertrees/Physical-Computing/blob/master/hw3/hw3.ino)

This assignment was a little difficult for me. I wanted to use multiple potentiometers to change the RGB values of an RGB LED but came across a few issues. Luckily my boyfriend was able to help me debug my circuit a little bit but he still had no idea what was wrong. If I had a potentiometer it would have been a lot easier, so I will likely invest in one soon. But I was wondering if we could review how to use a micrometer with our assignments? 

# Halloween Costume
Something like this?!!!!
[idk](http://zite.muchila.com/data/images/Codengine__9c1ed0fecf289d25eaa097f8a9b0d207.jpg)

Thinking of doing some weird space-tron-cyborg bodysuit / jacket combo.

> nice work. you need to move the section where you divide the `sensorPin` values AFTER you read them. read the values, then divide by 4. then use for `analogWrite`. there's sort of super fancy version of a [color dialer here](https://learn.adafruit.com/rgb-hsv-neopixel-dialer) - AD