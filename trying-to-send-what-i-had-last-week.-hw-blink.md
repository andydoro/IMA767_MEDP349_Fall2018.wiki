youtube

https://www.youtube.com/watch?v=vqkGj_At4F8



int ledPin = 13; // choose the pin for the LED
int buttonPin1 = 3; // button 1
int buttonPin2 = 2; // button 2
int ledPin2 = 12; // choose the pin for the LED
int buttonPin3 = 4; // button 3
int buttonPin4 = 5; // button 4
void setup() {
  pinMode(ledPin, OUTPUT); // declare LED as output
  pinMode(ledPin2, OUTPUT); // declare LED as output
  pinMode(buttonPin1, INPUT); // make button 1 an input
  pinMode(buttonPin2, INPUT); // make button 2 an input
  pinMode(buttonPin3, INPUT); // make button 1 an input
  pinMode(buttonPin4, INPUT); // make button 2 an input
}

void loop() {
  if (digitalRead(buttonPin1) == LOW) {
    digitalWrite(ledPin, LOW); // turn LED OFF
    digitalWrite(ledPin2, HIGH);
  }
  else if (digitalRead(buttonPin2) == LOW) {
    digitalWrite(ledPin, HIGH); // turn LED ON
    digitalWrite(ledPin2, LOW);
  }
}