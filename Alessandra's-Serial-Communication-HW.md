```
/*
HW 4 by Alessandra Vertrees - Serial Communcation
*/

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
  int delayTime = 50;
  
  //turn on LEDs from "left" to "right" essentially, two at a time
  for(int i = 0; i < 7; i++){
   changeLED(i, ON); 
   changeLED(i+1, ON);
   delay(delayTime);
   changeLED(i, OFF); 
  }

  //Turn LEDs back on in reverse order, two at a time
  for(int i = 7; i >= 0; i--){
   changeLED(i-1, ON);
   changeLED(i, ON);
   delay(delayTime); 
   changeLED(i,OFF);
  }

  
}
```