Inspired by the motion sensor included in my Arduino kit, I looked up a few projects to see if there were any simple way for me to do a very simple, motion-interactive sensor.  Sure enough, [Ammar Atef Ali's project on Arduino's Project Hub](https://create.arduino.cc/projecthub/ammaratef45/detecting-obstacles-and-warning-arduino-and-ultrasonic-13e5ea?ref=tag&ref_id=sensor&offset=7) illustrated a perfectly accessible setup for a beginner such as myself to begin playing around with motion sensors. 

[VIDEO DEMO](https://youtu.be/7eqypNw7H_w) (of my first attempt, warning, audio is LOUD)  The main problem I ran into was that instead of buzzing, the buzzer makes a clicking noise instead.  I know for a fact it's probably a mistake I made with my circuitry, but the fact that the buzzer consistently reacts whenever my hand is in range of the sensor shows the code and other parts of the circuit are working perfectly fine.  I'm grateful for Ali's code and tutorial because it helped reinforce concepts of circuit building and showed me how it applies to other outputs.  Still need to work on my coding a lot, though.  

Speaking of coding, here's the code I used from Ali's tutorial (I'm not uploading it as a part of my own repository or gist because it isn't mine, my code is derivative at best):

```cpp
/*
This code should work to get warning cross the buzzer when something be closer than 0.5 meter
Circuit is ultrasonic sensor and buzzer +5v and Arduino uno is used
a_atef45@yahoo.com
www.zerosnones.net
+201153300223
*/
// Define pins for ultrasonic and buzzer
int const trigPin = 10;
int const echoPin = 9;
int const buzzPin = 2;
void setup()
{
pinMode(trigPin, OUTPUT); // trig pin will have pulses output
pinMode(echoPin, INPUT); // echo pin should be input to get pulse width
pinMode(buzzPin, OUTPUT); // buzz pin is output to control buzzering
}
void loop()
{
// Duration will be the input pulse width and distance will be the distance to the obstacle in centimeters
int duration, distance;
// Output pulse with 1ms width on trigPin
digitalWrite(trigPin, HIGH);
delay(1);
digitalWrite(trigPin, LOW);
// Measure the pulse input in echo pin
duration = pulseIn(echoPin, HIGH);
// Distance is half the duration devided by 29.1 (from datasheet)
distance = (duration/2) / 29.1;
// if distance less than 0.5 meter and more than 0 (0 or less means over range)
if (distance <= 50 && distance >= 0) {
// Buzz
digitalWrite(buzzPin, HIGH);
} else {
// Don't buzz
digitalWrite(buzzPin, LOW);
}
// Waiting 60 ms won't hurt any one
delay(60);
}

```

As for Halloween costume updates, I have sketches lying around, but I need to find them first before I can link them... whoops!

> OK, this is great. About the buzzer, try writing some code to just have it buzz and see if you can get that working separately. I'm wondering if this might be the passive / active buzzer issue. You could also try the `tone` function instead of `digitalWrite`.