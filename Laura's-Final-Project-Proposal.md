<h2> Laura's Final Project Proposal </h2>
<p> Of all the Arduino projects I've completed this semester, the two that intrigued to me the most were the <a href="https://github.com/andydoro/IMA767_MEDP349_Fall2018/wiki/Temperature-and-Humidity-Displayed-with-Liquid-Crystal"> LCD thermometer </a> and my failed attempt at a <a href="https://github.com/andydoro/IMA767_MEDP349_Fall2018/wiki/Attempted-Twitter-API-Serial-Communication-with-Arduino"> Twitter controlled LED. </a> <br>
For my final project, I want to create something that combines and improves these two concepts. I am planning to make an LED Subway clock which is connected to the MTA's open API. The clock will look like a mini-version of the clocks in actual subway stations and will display the remaining minutes until the next train.<br> Although many similar iterations of this project have been done before, I intend to make mine unique and increase engagement by allowing the user to cycle between different subway lines--something I haven't seen done with this project before. <br><br> **Side note** Actual Subway clocks are slowly being changed from LED displays to LCD, I am electing to use an LED display for aesthetic purposes.<br>
<h2> Materials Purchased: </h2><br>
<i>(I am currently waiting on the arrival of these items)</i><br>
1.<a href="https://www.adafruit.com/product/555"> LED Display </a><br>
2.<a href="https://www.adafruit.com/product/2999"> Wifi Breakout (to connect Arduino to internet) </a><br>
3.<a href="https://www.adafruit.com/product/2077"> Proto Shield </a><br><br>
<b> Materials Already Owned: </b> <br>
1. Arduino Uno<br>
2. Soldering Iron<br>
3. Appropriate wires, resistors, etc.<br>   
   
> The WiFi module you've picked out: "Right now the Atmel-supplied library works great with Arduino M0's and M4s but does not work on Uno (328P) and may not work on other Arduinos." So you'll need to get an M0 or M4 powered Arduino. I'd recommend the [Feather M0 ATWINC1500](https://www.adafruit.com/product/3010) as it's essentially an M0 Arduino with the ATWINC module attached.

> Cool! I like internet connected displays. I was able to follow the directions for this project and get it working: https://github.com/chris-griffin/real-time although it's a bit chunky.

> I'm a bit concerned about the display you chose- there's no driver for it so it might be a bit clunky to control, and it's only in red. However, it does have a certain aesthetic. 