# Serial Communcation
![tinkerz](https://lh3.googleusercontent.com/11dkrBYbK3I9w_dYtNQ6s2tpT7NszVWbPM1E_HngubZbAymNv1p5UbchDTVWdxvndgtvfx8AxO0oVPbYXIptM6WJIk_pL66HaHt77LY530CtnDo3YD5J0LD_pu0pEUSnSBMGbBxWhCWpAxoSJPMEusRHvqazpvJFBKoc59JMtzw0AcAmK9U3BUu3oVOxKMrrMCgljpJ4TfE8aJNj2iaPA3NUZaYybsOP7rZXETGIFlYF17aOoFUHcwuvoRm2JCUrsXHjHEFEzdbhBv_Re4O0dxU8xopEAeCjLB4YbGMSsXmYNWTp5U7jWymuiPad2eN_Fj5hcSwjFwOVRRT8vhTwwSadScXTqoO-8NzDeGboUfi5KjwzjdksEaFC2XTFCZ4LB5hSWZCMZMmP5Nu5z93NM8T8-KplCLbMW6g97iKLR3V0wiYKqki6U4CIcsVGzu-h7Zbu5SxSoXMStZMxIyZeBP90ml2C3vfUSLtlr8gAGjs7of6P-5754XlYqLvbCL_myGjKLx3LIaG1wntOXiR9TQely6-BLzA7TwrCkFwP6btpPAZ3WO4fbwi7vC3UW3EEMsGW95CBvdjaOOfPli2eZ3Gtb1AOoAucfqNU6gMhhDvvxcFUN9s1bLcFxSLPauH-=w1269-h565-no)

### Photo of it working 
![serial-communication](https://lh3.googleusercontent.com/zZGUfb2WCE-DlQWAIQwdBiZHU67Ymt8gc9TWhGZwgQXmY1gEX5qg4EH32u6ogdCO3VC9Ei0rgFB_9ND37sC_qkf88L6oXezV1SrO3PLCRVikICi-jBliNznAlc2Yw6qcyWE4ls7R_Vfh5M-Xql_1dLXijd1TUA-Bi7NZWTuL8h4DYO6yrZgIygpGSqVDmVxeCA6B_dlvW5SC3QpxPBO-QrfoM-LMIpeZ3AmRvvX_kyXvPKza2NAECwJm-ydkEmSrlZmWH0NNRPzTHIiiIDwlNELup0fNACZlTWB7QKGoCmDTY1NkhlA3RqNwN7xw5HlIoqTslC4IqkEsjDU-hX61LTPxl7pAyoYuXcyeEuUBPt7M3QcSvyH7xF9AC_29bgrRMcWRWRzSZzssSvqho1lva85XIB5Xyr_r6pPq39zdtHfcbJnC5E6Z3AgNy5hKUctp-8l7EkmYnP-1wH5T5fnGZErpOqH1zrJN2CfNQvXJ_b6AJKwR4YKNUpbALBIJUm-V7BbFsSkn-oahyN0PZf2JyIz4AE-b4eSyproFCYZkiW5JCLd-L_llgQ8OJZTfkZP-L6CSxm-2c5E4aPorvCvp9njOBLMVuRu0ni8Gx0YEYcd7oZwbhrQd2QNPlNhjvwjV=w920-h1226-no)


### Code Snippet
This code is basically a remake of the knight rider light assignment but I animated the lights to turn on two lights at a time.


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

[link to code](https://github.com/avertrees/Physical-Computing/blob/master/wk4/wk4.ino)