# Programming Assignment
[Link to code!!](https://github.com/avertrees/Physical-Computing/blob/master/hw3/hw3.ino)

I actually posted an updated wiki on my personal git. 
[Here's the link to that.](https://github.com/avertrees/Physical-Computing/wiki/Potentiometer-Controlled-RGB-LED)

Basically. This is what I did.
 ![circuit](https://lh3.googleusercontent.com/lJ7mTDs8wbnMTd3_yyNUkKLF7FtpHBuJGnzKfr8N4zFMxMRTKmOy5VkhCYHJE7g2bhisjsmYZSgBnlWpS3lA4FFIYZiS3F3Tb-qwjA-1D5XXdxU-Dz-e-hr1IAWGla1Lia4lYcXpoXPw8p6TvhO5IxFSUYjMdp7ViqbAweeJj6dtF9nFpTE3zjhNA-n1ZkK1LkyNy1TMRI8rrXWE9ZDdaUaVEt0PqGxhhwJca-6XwBQxnJhPmVmC9Hha6topaAImk0v78k-a1jEJDxbICyYX8J3pMrxspSbvZTAn75nTHwo_w2E2v6l-usi9gphrM6BjAColPrcUvoju7tYuLzpnw7bWVNljtPeJoMQzGtSIeOSZ6J1YC_0EPEuZBl1i3DYl32xS3laZcP7XqzELk5-G37mzx81iw8EDqXMa15MPFnAESxvoW04uRlOLa9RIyQ9Bf-c0rK7Av_zj89R1bMyCDaVK2Ht4awdc9xhyfi7rW1Q7sqIcy53VKvNdNRugRMCNJ_nEzFb3MrR0Yy2sL2QKT7GG7bXzlWSuDetfK6G7PgUwT_vFA1Jj0i636CudFBOmjF8LRI0zfbfLBlbhKaTmoQ1kHLqmosEMK-f1YFcFJdedfvP4jLB_RopmWA9pFjhlnaU0x2XsoRaKXGRCMse8QIkobmT_TqHb5FWvoudGVIGkbfy4c_WtMjsznw=w1269-h565-no)

This assignment was a little difficult for me. I wanted to use multiple potentiometers to change the RGB values of an RGB LED but came across a few issues. Luckily my boyfriend was able to help me debug my circuit a little bit but he still had no idea what was wrong. If I had a potentiometer it would have been a lot easier, so I will likely invest in one soon. But I was wondering if we could review how to use a micrometer with our assignments? 

## Halloween Costume

![?](https://www.artificeclothing.com/em/shop/ProdImages/stync5.jpg))

Something like this?!!!!

Thinking of doing some weird space-tron-cyborg bodysuit / jacket combo.

> nice work. you need to move the section where you divide the `sensorPin` values AFTER you read them. read the values, then divide by 4. then use for `analogWrite`. there's sort of super fancy version of a [color dialer here](https://learn.adafruit.com/rgb-hsv-neopixel-dialer) - AD