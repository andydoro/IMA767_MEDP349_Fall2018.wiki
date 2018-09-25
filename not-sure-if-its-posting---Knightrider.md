https://www.youtube.com/watch?v=hqVd6-eZBl4


/* 
 this is knightrider. I have setup some loops, digital writes and delays to the output of leds. 
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(13, HIGH);   
  delay(50);                       
  digitalWrite(13, LOW);    
  delay(50);    
  digitalWrite(12, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(300);                       // wait for a second
  digitalWrite(12, LOW);    // turn the LED off by making the voltage LOW
  delay(200); // wait for a second
    digitalWrite(11, HIGH);   
  delay(500);                       
  digitalWrite(11, LOW);    
  delay(400);   
    digitalWrite(10, HIGH);   
  delay(1000);                       
  digitalWrite(10, LOW);    
  delay(1000);  
 digitalWrite(LED_BUILTIN, HIGH);   
  delay(50);                       
  digitalWrite(LED_BUILTIN, LOW);    
  delay(50);  
 
  
}