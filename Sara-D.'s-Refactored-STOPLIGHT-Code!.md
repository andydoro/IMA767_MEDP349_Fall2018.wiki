Here's a link to the [code's own gist!](https://gist.github.com/sdaless/d35e0b2e7fed84fbf0ec700a64a27f50)  The behavior is the same as the previous iteration of the stoplight code.

```cpp
/* STOPLIGHT - Blink - EDIT
Repeatedly turns three LEDs on for one second, then off for one second in succession. */

int timer = 1000;           
int ledPins[] = {
  13, 10, 6
};
       
int pinCount = 3;

void setup() {
// Specify that the pin is an output, not an input (makes it light up).
  pinMode(led, OUTPUT);
}

// The actual "on/off" commands for the LEDs, the length of time for the commands, and the loop function.

void loop() {

  // loop from the lowest pin to the highest:
  for (int thisPin = 0; thisPin < pinCount; thisPin++) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW);

  }

  // loop from the highest pin to the lowest:
  for (int thisPin = pinCount - 1; thisPin >= 0; thisPin--) {
    // turn the pin on:
    digitalWrite(ledPins[thisPin], HIGH);
    delay(timer);
    // turn the pin off:
    digitalWrite(ledPins[thisPin], LOW);
  }
}
```