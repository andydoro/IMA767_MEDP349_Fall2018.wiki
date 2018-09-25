# Knight Rider Arduino-LED Program

## What It Is

I programmed a series of 8 LED's to individually turn on and then turn off.
[Here's the code.](https://github.com/avertrees/Physical-Computing/blob/master/hw2.ino)

Here's a pic of a draft I made in TinkerCAD.

![Sketch of Arduino & Breadboard](https://lh3.googleusercontent.com/E0NW_Oux_AZKHR3YDBdulOwNAgD4HK9tSTrIRSySoXaDxCC3ZTrMcQ87TpNYjEJCc7fFYAqRcwnCbNn5671I5j4L5wwLHSECwM6U5ef6gK1EhhBazsJW_aaEpRZgCKxAwm28rRaUG83-iibVjHb-EGn6wk29QwBfczN0kspx1ZmWBbUN1u7O3vbBzci2IEPfJJhiCFrMfYswrWvuJMSqdhEDtDTxo-eiM4TiyKUAnJ0nc_GdCfcP-A68ubWqMdOFT1LcKmnWhOCLFuC5ZVmqHg8ir7c65UGdJBxwxNBpBMeG5GkqI283ZcXM8-2ovbTotGjXsqg0sjQgvoXGEPNzvKr-FH1-H8Tu9lWKiodw58DPWhGN6e5cPFzb7BVkkpZw-dffl9GZejuMqRbDdZSzvJIz3Zw2LwfYnvOyz9t8_LzWQQalu-ZTsbUr1_ttH_hKDq3YUCT7T9FMkh3Q0JIY7q9uk3ipdTHE_Sh5EdxZzPIduUmQ82DHb5cGHOOLSKPAe-I7QBOFJpFLZi55piNDvbgDFtaQVJcrDhWSZg-BX4fB2LHBD1kQZ7DaaQDn8ngPJlLTGqBiA3JLd-PHE4yG9S661SaF6kS-s1Ai7SH1rLNT23Ra2kahDSZYbEkIG3RAFin9MI8cabErofLmJKeBfM9JlHDn6xuoodgcqR7Yx6sSQgvV291yYmqutQ=w1280-h516-no)

## How I Made It
I used TinkerCAD to sketch out the breadboard and the code for this assignment earlier last week.  

I immediately realized two problems when I sat down to prototype this assignment.
1. Our Arduino kit only came with 5 LEDs 
2. Our Arduino kit did not come with 560-ohm resistors. 


![Materials](https://lh3.googleusercontent.com/MXRd7bMyCLg-wFSlrPmI0ipZrqrWpk35la0WuEDWmAXI-8FgQEeNJYaWiqN-AIhpL3PcW4mkAYLAbX-xEupoDJs9UqCQAjGKp-MBiPN2YVAQtLr29sSEl7V45hDGa56YKzsxQ9YvhacexqKobangZyXUZy7alAAx93kNBCNdSn_mZOy5jbbOK_PtZUVRplJZ_0-97Rh2I5_W2zbmQb37rjRgkNsUV7g-FAeo3ZbnfWyLq1gh3CixsEdChKGjWuy8lfIOWlzoM_vix-GEq_KnWVwJQGSkwFy2f4268bEhxC_XF71df_kUznc0MEuHhGd3rsJU8Nto49mMLF1ZthsNKvY7efrayamfyUAaJ1fAmyK6bgi6N6pK6I62RoNkkux1z1JtEEyCizFBgjJvOX6E0jNYF1Kj-RZwUjbWBiEWqSdPqYNwGAF7OJg4E6IUgc1WydQ60BVSIKCA9e6mDSql1xHgufazkpl7U3IOizsYHDz3Ql0eAdUaI0cw0XRxWThfTYR5Z1Mi1jmHB5g3ehOmb5d-9gnCmrJ1RLCVdlItXgmLnoHXLH61y0pnZYVPw3cR85YdZVLPoUTZFVKiZ2CN8ab_7hITAzPmqUxj9q3yOj-M5fHMCIryF2vFUt3LK_iX=w994-h1324-no)

I was upstate when I started prototyping this, so I was stuck with my 5 LEDs and lack of 560 resistors. 
So, I had to get creative. 

The images I have here are from the modification of my original code and circuit since I had to use 5 LEDs instead of 8. 

I also had think what I knew about circuits from high school physics. I remembered that resistance could be added in a series circuit. The problem I faced was that I had absolutely no idea how to apply this in real life. 

_**I Googled it.**_ 

It was easier than I thought. I used 8 330 ohm resistors and 8 220 ohm resistors to get 550 ohms of resistance per LED [yes, 550 is not 560]. Anyway, I grounded the 330 resistors and put the 220 resistors between the 330 ones and the cathode end of the LEDs. 

From here, I just had to connect each LED to a digital pin on the Arduino.

![Board](https://lh3.googleusercontent.com/fFo3FxC1x9q94KvpYl6eXOSNH7JvW7D8xiZZep_5r4Gk-BddkRCLkw7DdOfB3ECpfYbIsmGhQSZFTSeC-hr8a9OlF9dodJQztPCgEUSAkDHzgFcdHtx2zsdSlnd_fENRBHJ9LFiDP2h5RNJxp01eHLlLrAuVgULuGTA-LyFh0c8NDq6i0a91-w9bfISctmXR4DvtgrBrzyhFBmRqZGfX8gzlW9Rpw8O9Wre7oG4j_7dAr-jmD1P9ZxtV0fp0Vo9sPpQw1lDXG0k4RfBSFvkgJTUX-ggzrYuqbH39pSKUJUuJHUNFB0Bjns0WHOwDuqufmB9Xg4ia0zjmrrSctFfV9o6CZSUm2hEAXs5x6hmwG2t3s2FLQxucm_Dj1hzR0o5poHtHRw8cPpNlpqLVikOlcbg4E8lCwjW5PMVzFCeVEE8Njvt60e-U96dT2ivWLxtqxsewW_-eF1WALOr6wKpKoaw8WtEehcCCqnKfN-YNe9K5RoeFRP9siqLCMpcKOIY1YqahnEdKWXtxgUnuyAWnQIBJxJuX2kshhFvqdJbyO8TB-G0mKza3wWUHLN2xz9zTMipSYouTb91V0GoDybEqMIXO8_6bUVK5eUBPfkLcWs4q9I-ML09BgtXVzJrEwxt9=w994-h1324-no)
[Video of my code working](https://photos.app.goo.gl/sh62T8fvjy6TKHoD8)

When I got home on Sunday, I found a few more red LEDs that my dad had laying around. I added them to my breadboard and changed the code to work with 8 LEDs. 

After I finished that, I got trapped into Knight Rider's crazy theme song and tried recreating it in Arduino for a piezo buzzer...

I wish I could say that I accomplished my goal, but sadly I didn't.

[Attempt.](https://photos.google.com/photo/AF1QipM7JjU3iX8OyZZuBFmlZHvjfmtoU6ipsfi3F1pI)

_Voila!_