[VIDEO DEMO](https://youtu.be/YkoaywFmAGw)

[.ino FILE](https://gist.github.com/sdaless/dd89ddbeda9b8e05f23667b17318b104.js)

### Concept

The second I saw the diagrams for the [8 More LEDs](https://learn.adafruit.com/experimenters-guide-for-metro/circ05-intro) project on Adafruit.com, I figured I had my work cut out for me.  Even when taking inventory of the materials needed, I lacked all the red LED lights the project needed.  That's where the tacky-but-cute idea of doing the colors of the American flag came in.  

### Execution

As I usually do, I ran into a few snags with the other materials required for the project.  The most notable snag was the lack of 560 Ohm resistors.  Like in the last project I built, I substituted the 560 Ohm resistor with the 330 Ohm resistors that came with my Arduino kit.  I think using lower resistors is what makes the LEDs shine as bright as they do on the breadboard-- but I hope using lower resistors won't do any long term damage to the LEDs. 

### Takeaway

The importance of following the directions of the Adafruit tutorial for this project can't be overstated.  Once I was plugging in the wires from the IC to the LEDs, I found myself checking, double-checking, and triple-checking what was connecting where.  One thing I found really helpful, though, was using a small pair of tweezers to help plug things into place once there were too many wires for my fingers to wiggle through.  I'd like to think the tweezers kept me sane.


### In Case The Gist Link Doesn't Work...
```
//oh man that's a lot of code™
//A program that lights up each row of LED lights sequentially 
 
//Pin Definitions
//Pin Definitions
//The 74HC595 uses a serial communication 
//link which has three pins
int data = 2; 
int clock = 3;
int latch = 4;
 
//Used for single LED manipulation
int ledState = 0;
const int ON = HIGH;
const int OFF = LOW;                    
 
/*
 * setup() - this function runs once when you turn your Arduino on
 * We set the three control pins to outputs
 */
void setup()
{
  pinMode(data, OUTPUT);
  pinMode(clock, OUTPUT);  
  pinMode(latch, OUTPUT);  
}
 
/*
 * loop() - this function will start after setup finishes and then repeat
 * we set which LEDs we want on then call a routine which sends the states to the 74HC595
 */
void loop()                     // run over and over again
{
  int delayTime = 100; // # of ms to delay btween LED updates
  for(int i=0; i<8; i++){
  changeLED(i, ON);
  delay(delayTime);
}
  for(int i=0;i<8;i++){
  changeLED(i,OFF);
  delay(delayTime);
}
}
 
 
 
/*
 * updateLEDs() - sends the LED states set in ledStates to the 74HC595
 * sequence
 */
void updateLEDs(int value){
  digitalWrite(latch, LOW);     //Pulls the chips latch low
  shiftOut(data, clock, MSBFIRST, value); //Shifts out the 8 bits to the shift register
  digitalWrite(latch, HIGH);   //Pulls the latch high displaying the data
}
 
/*
 * updateLEDsLong() - sends the LED states set in ledStates to the 74HC595
 * sequence. Same as updateLEDs except the shifting out is done in software
 * so you can see what is happening.
 */ 
void updateLEDsLong(int value){
  digitalWrite(latch, LOW);    //Pulls the chips latch low
  for(int i = 0; i < 8; i++){  //Will repeat 8 times (once for each bit)
  int bit = value & B10000000; //We use a "bitmask" to select only the eighth 
                               //bit in our number (the one we are addressing this time through
  value = value << 1;          //we move our number up one bit value so next time bit 7 will be
                               //bit 8 and we will do our math on it
  if(bit == 128){digitalWrite(data, HIGH);} //if bit 8 is set then set our data pin high
  else{digitalWrite(data, LOW);}            //if bit 8 is unset then set the data pin low
  digitalWrite(clock, HIGH);                //the next three lines pulse the clock pin
  delay(1);
  digitalWrite(clock, LOW);
  }
  digitalWrite(latch, HIGH);  //pulls the latch high shifting our data into being displayed
}
 
 
//These are used in the bitwise math that we use to change individual LEDs
//For more details http://en.wikipedia.org/wiki/Bitwise_operation
int bits[] = {B00000001, B00000010, B00000100, B00001000, B00010000, B00100000, B01000000, B10000000};
int masks[] = {B11111110, B11111101, B11111011, B11110111, B11101111, B11011111, B10111111, B01111111};
/*
 * changeLED(int led, int state) - changes an individual LED 
 * LEDs are 0 to 7 and state is either 0 - OFF or 1 - ON
 */
 void changeLED(int led, int state){
   ledState = ledState & masks[led];  //clears ledState of the bit we are addressing
   if(state == ON){ledState = ledState | bits[led];} //if the bit is on we will add it to ledState
   updateLEDs(ledState);              //send the new LED state to the shift register
 }

> that Gist link doesn't work- instead it's some sort of horrifying .js file (javascript?). these LEDs never fade! It's definitely important to triple-check everything when doing physical computing... one mistake and things may not work.