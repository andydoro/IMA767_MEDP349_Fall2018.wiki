From this article, I very much found myself thinking about the potential advantages and disadvantages which are associated with the advancements of technology. 

On the one hand we see that technology enables us independence and autonomy, however on the side of things there is a much more serious problem of surveilence and when our privacy is being more violated. 

Another issue which I feel is also important to be addressed, is the juxtaposition between the chemicals that are emmited from products for example our mobile phone or a dishwasher. Yet despite this going on, there is also the sophisticated quality of actually how the product works beneath the physical product which isn't always spoken about.

*/


// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(10, OUTPUT);
  pinMode (8, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(10, HIGH);   // turn the LED on (HIGH is the voltage level)
  digitalWrite(8, HIGH);
  delay(1000);                       // wait for a second
  digitalWrite(10, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
  digitalWrite(8, HIGH);
  delay (1000); 
  digitalWrite(8, LOW);

Video: https://youtu.be/DJ35V4zLWCc