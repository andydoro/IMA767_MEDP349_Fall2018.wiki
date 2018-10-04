
https://imgur.com/a/3Lg4Ws1



```cpp
int red = 10;
int yellow = 9;
int green = 8;
int button = 12; //switch button pin twelve


void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  digitalWrite(green, HIGH);
  
}

void loop() {
 changeLights();
  delay(14000);
  

  if (digitalRead(button) == HIGH){
    delay(20); // hell yeah
    if (digitalRead(button) == HIGH) { 
    // press and lights change
      changeLights();
      delay(14000); // 14 delay seconds
    }
  }
}
```
