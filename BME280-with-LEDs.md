# BME
I basically used the BME sensor and used the temperature data to control the number of LEDs that would be turned on in a series. 

I wanted to use the shift register, but that was a little complicated. I think the BME sensor would be cool to integrate with some of my neopixel strips, too. I will try these out tomorrow.

```cpp
///BME Includes
#include <Adafruit_BME280.h>
#include <Wire.h>
#include <SPI.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BME280.h>

//BME VARIABLES
#define BME_SCK 13
#define BME_MISO 12
#define BME_MOSI 11
#define BME_CS 10

#define SEALEVELPRESSURE_HPA (1013.25)

Adafruit_BME280 bme; // I2C

//global temp variables
float minTemp, tempCelc, tempFar;

//LED VARIABLES

//Used for single LED manipulation, could be used instead of HIGH/LOW
//int ledState = 0;
//const int ON = HIGH;
//const int OFF = LOW;

//array of LED pins
int num = 8; //global number of LEDs for loops to access
int leds[8] = {2, 3, 4, 5, 6, 7, 8, 9}; //array of LEDs for ref                       

unsigned long delayTime;

void setup() {

    //BME //test 
    Serial.begin(9600);
    Serial.println(F("BME280 test"));

    bool status;
    
    // default settings
    // (you can also pass in a Wire library object like &Wire2)
    status = bme.begin();  
    if (!status) {
        Serial.println("Could not find a valid BME280 sensor, check wiring!");
        while (1);
    }
    
    Serial.println("-- Default Test --");
    delayTime = 1000;

    Serial.println();

    //turn on all led pins to OUTPUT
    for(int i = 0; i <= 8; i++){
      pinMode(leds[i], OUTPUT);
    }
}


void loop() { 
    //BME
    //set global temp variables
    tempCelc = bme.readTemperature();
    tempFar = (bme.readTemperature() * (1.8)) + 32; //convert celcius to farhrenheit

    int ledIndex = (int)tempFar/10;  //return the integer value of the decimal in the 10's place 
    //(assuming the temperature in farenheit is less than 100 - which I think is fair)

    //turn on all the lights
    for(int i = 0; i<= ledIndex; i++){
      digitalWrite(leds[i], HIGH);   // turn the LED on (HIGH is the voltage level)
    }
    
    
    printValues();
    delay(delayTime);

    //turn off all the lights
    for(int i = 0; i<= ledIndex; i++){
      digitalWrite(leds[i], LOW);   // turn the LED on (HIGH is the voltage level)
    }
    
    printValues();
    //delay(delayTime);
    delay(delayTime);   
}

void printValues() {
    Serial.println();
    
    //Print degrees celcius 
    Serial.print("Temperature = ");
    Serial.print(bme.readTemperature());
    Serial.println(" *C");
    
    //print degrees fahrenheit 
    Serial.print("Temperature = ");
    Serial.print(tempFar);
    Serial.println(" *F");
    Serial.println();
}

```
[link](https://github.com/avertrees/Physical-Computing/blob/master/week6/week6.ino)

# Halloween
--photos will come tomorrow
![EL Wire bodysuit](https://lh3.googleusercontent.com/0_6FSnkKBHhF1e-r5Qdqd94C0s8PhSuAqxOY-igyH2M4jw1pwKYjluQNUR0jqqTt2YW4U8iDtZacdDvVbz-3GZGcP3HnKwNlfy_eV70xISsK7_cUOu0fyx7vQCAGh-Rh8I9UyWUmfn0msQwtbhEJVD3qrLCxyYCAm6VkYniEgAOiU43v9iU8Ds--P3ktBdt6xYnJMfV78znITErUfmlbCIaHBll_kB8lIYtvesjYxMZl0RrBLJLT5Rr0Yt3pMFK7PAUEyOZojJfO9zCe5ivEcxF139I_JOHBj_XVcWypQ_Xf0SqhUj761JQIeyt2r06_dbxtRfGm9FIT-bDBpHargjidBlbx79PZrjsZCYKoawaS8Ollj0eQ58nv_UynqLglO7FPODscEoL47cziRiQ59deMGhaP-T7Y_fiATppKjh6Ew50KUrKlxiX-10sGMO4UGX6y5Anli62UjW6e49MJ3qlIAFQACUwr83vkUASr7MCwdvE0-rT6EvcB_YbTmUZlrm52o9ve4ZtspkGORlFZzDjgDi8ZxAAqPdnKAcoH1v0ZWyOjLQR_k-9fnXofff39wWyM0Emu76WizysEghWmtgyI6_v-0lpUEp1yhZxKiQzwIj82NbfF3wwVuV4zDBgqG-DTADxuUUyXqfGAGxDRlKDCVw=w1026-h1326-no)

This is kind of what i'm thinking about for my costume. Using blue and purple EL Wire I should be able to come up with something similar to this. I'm thinking I can arrange the wires so that the batteries are all on one side and can be put into a fanny pack.
