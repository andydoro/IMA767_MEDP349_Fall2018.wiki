<p>For my final project, I combined a wireless ESP8266 microcontroller with an LCD screen, and used the MTAs API to parse real-time train data.<br></p>
<a href="https://www.youtube.com/watch?v=JuZyyCTLU6c"> Video of Clock Updating with Live Info </a>
<h2> Step 1: Handling the API </h2><br> 
<p> This was the trickiest part because the MTA API does not have a standard endpoint URL like some other APIs... instead it uses GTFS (Google-Transit-Feed-Specification), which is essentially a very large binary file that needs to be specially handled and parsed. To avoid this very complicated process, I used a <a href="https://github.com/jonthornton/MTAPI/tree/master"> python flask app </a> that was specifically created to handle this data and send back data as simplified endpoint URLs. <br>
First, I had to run this flask app form my own localhost:5000, then I used a program called ngrok which turned my computers localhost into a public URL... thennnnnn I pointed my Arduino code to this URL to begin parsing the train Data.<br>
<h2> Step 2: Parsing Time! </h2>
The ArduinoJson library I used made this process extremely simple, the program ArduinoJson Assistant essentially did most of the parsing work for me by analyzing the structure of the MTA Json. Side note- I also used an API for the current time so I could write an equation to find the minutes until the next train.
Fortunately, the clock seems quite accurate when compared to the SubwayTime MTA app with a few small buggy-exceptions:
<br>
<a href="https://gist.github.com/laurastephaniecortes/d16db6a0596cbba966f388ec2a717c09"> My Code </a><br>
<b>***BUGS *** </b>sometimes,  after the train is 0 mins away, the time will briefly display as '-1 mins', also---if the code runs for a long time without resetting it will add an extra 's' to mins.. this is fixed by pressing the reset button on the ESP8266.<br>
<h2> Step 3: Wiring! </h2>
I am using the 3V power supply form the ESP8266 to power the LCD--it is wired thusly:<br>

<img src="https://i.imgur.com/MlfG2zM.jpg"><br>
<img src="https://i.imgur.com/epRTrvU.jpg"><br>
<img src="https://i.imgur.com/VaFRg1O.jpg"><br>
