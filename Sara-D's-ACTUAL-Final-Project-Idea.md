### What is it?
"Dance Bop" (still a working title), a handheld, two-player reaction time game.  Players complete a series of directional gestures with a joystick in time to music.  

### What does it do?
The LED screen displays randomized arrows to the beat of a player-chosen song.  When players successfully complete the gesture shown on the screen, they can progress to the next level and/or beat the player they’re competing against.

### How do you use it?
Through a laptop, players select their desired game mode (one or two player), desired level (basic or difficult), and one of three songs, each of which fall into the general speed categories of slow, medium, and fast.  After customizing their gameplay, players then push the joystick in the direction of the arrows as they appear on a small LED screen.  If a single player successfully gets to the end of the song with minimal mistakes, they win.  In two player mode, whichever player makes the least amount of mistakes wins.

### How does it work?
Generally, players will be able to customize their gameplay by either typing in their selection or navigating to their desired selection via the directional keys on the keyboard.  Once the game starts, the arduino code will pick a direction randomly (left, right, up, down) and communicate the selected direction to the LED display, along with an expected input from the user.  If the user inputs the “expected” direction, the game progresses.  If the user inputs an “unexpected” direction, the mistake is counted as a “strike.”  Depending on the amount of strikes a player has at the end of the level, the player will either fail or pass the level (or win/lose against their opponent).  If they pass level one, then the game will automatically progress to level two.  

### Who is your target audience?
Anyone who likes reaction time games and music.

### Where is this meant to be seen?
No where specific; its setup makes it a somewhat portable game.  The demo I’m interested in setting up in class, however, will be a lot more involved and make use of the class speakers— and possibly projector.

### Why are you interested in it?
I’ve played Dance Dance Revolution and Bop It before, and really enjoyed both games.  There’s something very satisfying and fun in rhythmically doing something to music, even if it’s not dancing.  Playing these type of games with other people makes it even more fun, and I wanted to share that experience with the class in my final project.

### Why should other people be interested in it?
You can decimate your friends with your superior reaction time while Despacito plays.  It’s all the fun of Dance Dance Revolution without the physical activity.  I don’t know how I can sell it any better than that.

### Materials needed:
* (2) small, between 8x8 or 4x4, LED matrices
* (2) joysticks
* A full-size breadboard
* Breadboard plate/holder
* Better knowledge of Arduino coding