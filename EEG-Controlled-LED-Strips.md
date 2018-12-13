# EEG Controlled Neopixels
This is an extremely less complicated version than the one I intended to do. I might bring more stuff into class to make up for not being able to figure out the IOT stuff, but this is what I have so far. 

links?
video: https://photos.google.com/album/AF1QipMD8Hj_7zhWC-ew0cb2zDIEd2_7ySB-7FPfj6um/photo/AF1QipNBV3vuw746iOjhu-AvQyRDw5Fl_HYdt-2OKcKh
https://photos.google.com/album/AF1QipMD8Hj_7zhWC-ew0cb2zDIEd2_7ySB-7FPfj6um/photo/AF1QipOor6ZE4pYpTjTKgvGtdh8sduVVPxGeEcMUVVtv
https://photos.google.com/album/AF1QipMD8Hj_7zhWC-ew0cb2zDIEd2_7ySB-7FPfj6um/photo/AF1QipMcRaG6pl_KGNOvwaRh4dhfrzdhrImnJemQkjBZ
https://photos.google.com/album/AF1QipMD8Hj_7zhWC-ew0cb2zDIEd2_7ySB-7FPfj6um/photo/AF1QipMYpEv0imZXNE142_ngYVvbbTqMhp-fxGJJySwE
https://photos.google.com/album/AF1QipMD8Hj_7zhWC-ew0cb2zDIEd2_7ySB-7FPfj6um/photo/AF1QipMnXHEPU2S5UxogE9gpt2Vi2B57M232X1IRepee
## Code

Gist: https://gist.github.com/avertrees/ebd5a62f8494d653866b58a3612da164#file-finalgist

## Parts
1. neopixel strip (i used the neon flex neopixel strip)
2. power (the strips I used run on 12 volts instead of 5)
3. female connector 2-pin DC power jack adapter 
3. wire!
4. arduino uno
5. max msp
6. usb cable for arduino
7. a computer
8. arduino IDE.

## Schematic
![schematic](https://lh3.googleusercontent.com/i2kEmRq_QP7MtyC7gxoHdn3NfjUyVt5aIMHl3OazaSZi4p6_uv3nF4VwfuLf-kc3lXRdNSkL-TpLFXzMaKEwAiZ9X8_NkSEJ_5V7KfOm-fliWXW_dDOb9DNbfJNdUPrke1vIkEQVKfw6EenCewHgHz8Qqw-YqcaLdaLgdy_mOjBeAs8zTc5ngjkXVlV6LJSx3YmhBeTPFUB8ljwwvMfdEN--wamBQVJNLdmhcAazZUajyWMX9FGRwNjHI_FztoN9TWSuXYeRrdalBc1p-1dd3xCGnixPdfF0PE1gI7pXAvQ8w0gdHKcwvfhuSeg7YVx7uzrnl_6YCHPS9JyArbrrcaeUZTFx3x0clC9G2x9YlgHX2GvbidqsuH3TfgSJCTN8bkjDyKv8kxp7uuoOIzkDqM3htnqVGTGdHRrRAMek0U7162c7lIQH-BYywBOnoz5JFMrYSHuF4Bohmw9z3XzYdT2OBCKs593-kF_qpRrdG4PW_jZwuLeE1MOUVCv1bSkVZJaGP6RA38NVvobpzn_F-ZFgDYf6zG1UyL2stXwq4KOLPyIAxreT9jEz1Fn4Kl8pBAESPwM2pNqJLmbMwbpuPiPDLY9Bd3wXK_fSW8cpy3YK7uJxsU2C3rhiOpydc1qU79joUoKl8MhDAqTDbYbY60pnlg=w1260-h546-no)

## Setup with Max/MSP
The EEG connects to Max/MSP via OSC. I have to connect the EEG to my phone to stream the data to my computer, and then the data comes in.
From what I understand, serial communication is sent in bytes. So In Max, I calculate the running average of the delta waves and scale that value between 0 and 255 (one byte). From there, I send the data as an integer using the serial object in Max, making sure that the baud value of Max and the Arduino are the same. 

##Arduino Code
The integers are sent to the Arduino through serial and the HSL values are turned into RGB. The HSL to RGB conversion code can be found at this git repo:
https://github.com/Mazaryk/neopixel-hsl/blob/master/NeoPixel-HSL.ino


## Pics!

![serialcom](https://lh3.googleusercontent.com/UQStdWQWBWoRlrc9gD1EI1OoFQkf8YHqg-IOBtwJAN5Fn2nr1RPHVeVE8oCKNEsZil01_LMU_YHqLNNfMPBetuuggXqZ1DA5kPRjNKSasBGV6UFZAjotAElEdc-kU_4YZ54jRv7tPpaF60GGLQVGn1qGtgRI8_-OTWIyGoz4gByQTU9mgilStksJtyikfSpf6HwwXCpcTZ3QsrB3gaMXNr9zFZXoiJgn35zzMSLakfczDdTU5xgBXB4aJMQoG3TqEQoMVCMmumNGjWgeLLjwPdsNtnY-LSq_dkpgiKaR2QA4Pxya7xX_boHf6PN24IhRaQXKCVh9QnyiLA9mruypTReo76pM0tvt6lx8CgM7QVnyJpCQp4-7pv6NZIngdvrWsFUVlJ1HcS2o8oz9oolFvS3VsGZZ3-hcJxLHwCapvRNivHBXMJCzZ7yyCMLWqJY2CeubdGbuZS4EuU0TGXv3Nb7SHLrIDqLUgfCzfuyagbhwbPyFcqtWld5HzKPpqYmidyojBC69Ydv-H0WDhI1wMuKwMoIQY3kA04zuU2EsXsgeEPgImhLp8qj-jHCSSytSHer_OkPRc6MziloV6q71VS7108qqEi10lsnIfXqbcDcS-NjgWc676e2L61ZxTOvAzQMfSr9S1KSrYt-CDXaVR7HfnQ=w966-h1286-no)


##They Work!
![LED's](https://lh3.googleusercontent.com/z-21lkhmWstoFPnhUzHSkwLhOriCkk7X6qpudCSLnPFZNm7wAP0LbT0KzbeHNfj1rMM8uFUDUaGJ57yEzY7geao_dxxTzDWmBmcuFgM4hJXD7LX9rvq--A1mJJ7ko-bfJWKesozV6iHLQbfTEOtG3cyMz2DslyvdYXLt4A2n_dP2KEYoyEluEASYBiUNXM5tOCIPN489hF_IV3kq-tjtK_agzQyW1sj1F9WEYekQxhWUB9m-DD76jZhcUk0EsSZd9sqmFSTC9k30-j5vmIwYH4h6Hib2Cyjk-2M3H7HaFFuB172qwjRmayDKWNqlvXy_OaeBxpJmCAdDcxVblkRHRjPcqdrMMeo_xB8rgix6eCyQ5lea0U_4np6iTDN-AHCJLwsyoTlSRyrrWRzvkuQ-9ofCPzR5ZNwZvMR2EApYTZv_egZSbudSO8fFLrZnk9j8b_AG5Fvl5jFbmwvqu4yH1Q7gBMCMXwObP8BfgE445nXXVV7NhN462r3E_cmoDQswUXSafAp70oEquiOrMfp9BFJRDdQ5PSQidEnye3wTztOYc4ufGdjyxaEIyrhnDBgL9_jgq2CddHrQyW2225zBQn4MV24a5qGm5Y-azEQ6I8GZ5YHB7_Mu_Z5rwsQnK_BO_Rezonz4DYtZWiOQ8dmRQGh5aw=w966-h1286-no)

##Code for Arduino
`//neopixel library
#include <Adafruit_NeoPixel.h>

//define neopixel data pin
#define PIN 6
//neonpixel flex strip has 20 pixels.
Adafruit_NeoPixel strip = Adafruit_NeoPixel(20, PIN, NEO_GRB + NEO_KHZ800);

//
// variable setup
uint16_t hue;          // hue for LED's... this is where we will store incoming serial data
int serialvalue; // value for serial input
int started = -1; // baseline for serial input

//setup serial and strip.
void setup() {
  // we need to set up the serial port for communication with the computer
  Serial.begin(57600);
  started = 1; // set the started flag to on
  strip.begin();
  strip.show(); 
  demo_setHue(300); //set hue to some hue. 
  delay(40);
  pinMode(13, OUTPUT); //use builtin led on arduino as a debugger

}  // end of setup

// the loop part of the sketch
void loop() {
  
  // Store serial data into a variable that can be referenced to change the color of the LED's 
  // ----------------------------------------------------------------------------------
  if (Serial.available() > 0) {  // if we have incoming data from the computer...
    serialvalue = Serial.read();    // get one byte from the serial port
    demo_setHue(serialvalue);       //set hue to serial data
    digitalWrite(13, HIGH);      // turn the pin ON --serial avail

  }  // end of if for Serial.available()
  digitalWrite(13, LOW);      // turn the pin OFF - serial is not avail

  // This is where is check the current value of the potentiometer, and send the value if it has changed.
  // ----------------------------------------------------------------------------------------------------
  serialvalue = analogRead(0) >> 3;  // I'm not sure if this is necessary but for some reason it made my code work?
  
  if (serialvalue != started) { // make sure it has changed...
    Serial.write(serialvalue);      // send the byte to the computer
    started = serialvalue;      // save the new data
    Serial.println(serialvalue);  
  }  // end of if values have changed
  

} // end of loop()

/**
 * Demo setHue
 * 
 * Set hue of pixels to designated color.
 * 
 */
void demo_setHue(uint16_t h) { 

  static uint8_t n = strip.numPixels();
  
  uint16_t hue1 = h; // hue values 0-359  
  uint8_t saturation = 100; // saturation values 0-100
  uint8_t lightness = 50; // lightness values 0-100
  
  uint32_t color;
  uint8_t i; 
  
  for(i=0; i < n; i++) {
    color = hsl(hue1, saturation, lightness);
    strip.setPixelColor(i, color);
    strip.show();
  }
}



/**
 * ----------------------------------------------------------------------------------
 * The code below is from a github repo for converting HSL to RGB
 * for neopixels... 
 * credit: github:https://github.com/Mazaryk/neopixel-hsl
 * Header of git page:
 * NeoPixel HSL
 * 
 * Author: E. Scott Eastman
 * Date: Feb 2017 
 * 
 * Add HSL to RGB Color space conversion. Originially designed to 
 * work with the Adafruit NeoPixel Library
 * 
 * MIT License
 * Copyright (c) 2017 E. Scott Eastman (Mazaryk)
 * 
 * Author is not associated with Adafuit or NeoPixel 
 *
 *----------------------------------------------------------------------------------
 */
 
 /* 
  *  Map HSL color space to RGB
 */
uint32_t hsl(uint16_t ih, uint8_t is, uint8_t il) {

  float h, s, l, t1, t2, tr, tg, tb;
  uint8_t r, g, b;

  h = (ih % 360) / 360.0;
  s = constrain(is, 0, 100) / 100.0;
  l = constrain(il, 0, 100) / 100.0;

  if ( s == 0 ) { 
    r = g = b = 255 * l;
    return ((uint32_t)r << 16) | ((uint32_t)g <<  8) | b;
  } 
  
  if ( l < 0.5 ) t1 = l * (1.0 + s);
  else t1 = l + s - l * s;
  
  t2 = 2 * l - t1;
  tr = h + 1/3.0;
  tg = h;
  tb = h - 1/3.0;

  r = hsl_convert(tr, t1, t2);
  g = hsl_convert(tg, t1, t2);
  b = hsl_convert(tb, t1, t2);

  // NeoPixel packed RGB color
  return ((uint32_t)r << 16) | ((uint32_t)g <<  8) | b;
}

/**
 * HSL Convert
 * Helper function
 */
uint8_t hsl_convert(float c, float t1, float t2) {

  if ( c < 0 ) c+=1; 
  else if ( c > 1 ) c-=1;

  if ( 6 * c < 1 ) c = t2 + ( t1 - t2 ) * 6 * c;
  else if ( 2 * c < 1 ) c = t1;
  else if ( 3 * c < 2 ) c = t2 + ( t1 - t2 ) * ( 2/3.0 - c ) * 6;
  else c = t2;
  
  return (uint8_t)(c*255); 
}`

