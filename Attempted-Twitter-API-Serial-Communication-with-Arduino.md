For my project I wanted to set up an LED that would blink whenever a tweet with #MAGA was created. I used my twitter development keys to access twitter's API, but unfortunately I wasn't able to establish communicatin between my python code and my arduino.. not sure why.

<a href="https://gist.github.com/laurastephaniecortes/8dad0f55483c2716a6ad8959009668e0"> Python Code </a>
<br>
--this code is supposed to search for tweets containing the string "#MAGA" and whenever a tweet is found--communicate with the Arduino via the /dev/ttyAMC1 port. Unfortunately it doesn't work correctly.
<br>
<a href="https://gist.github.com/laurastephaniecortes/83eaba297e5d27df5bc04d8f94720c89"> .ino Code </a>
<br>
p.s. this project is based off of <a href="https://www.youtube.com/watch?v=5mkBHE_q2tU"> this lovely man's tutorial </a>

> I was able to use Python to send a text file to Arduino through serial- I created a gist so you can see my code- hopefully this helps https://gist.github.com/andydoro/eedc2c8d73317e5249f705ec8837549e
