[VIDEO DEMO](https://youtu.be/K5RkyONn0xM)

![A picture of Arduino code schematics](https://drive.google.com/file/d/1BBR4Uf557VeNRwchES3L-5L-XKfgKYKl/view?usp=sharing)

```
//Sara's button blink

const int buttonPin1 = 34;     
const int buttonPin2 = 40;
const int ledPin1 =  8;
const int ledPin2 = 5;
const int ledPin3 = 13;
const int ledPin4 = 3;      

int buttonState = 0;         // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  pinMode(buttonPin1, INPUT);
  pinMode(buttonPin2, INPUT); 
}

void loop() {
//RED pin controls
  if (digitalRead(buttonPin1) == HIGH) {
    digitalWrite(ledPin1, LOW); // turn LED OFF
  }
  
  else if (digitalRead(buttonPin1) == LOW) {
    digitalWrite(ledPin1, HIGH);   // turn the LED on (HIGH is the voltage level)
    delay(700);                       // wait for a second
    digitalWrite(ledPin1, LOW);    // turn the LED off by making the voltage LOW
    delay(700);
  }
  
//BLUE pin controls
  buttonState = digitalRead(buttonPin2);
  if (digitalRead(buttonPin2) == HIGH) {
    digitalWrite(ledPin2, LOW); // turn LED OFF
  }
  
  else if (digitalRead(buttonPin2) == LOW) {
    digitalWrite(ledPin2, HIGH);   // turn the LED on (HIGH is the voltage level)
    delay(700);                       // wait for a second
    digitalWrite(ledPin2, LOW);    // turn the LED off by making the voltage LOW
    delay(700);
  }
}
