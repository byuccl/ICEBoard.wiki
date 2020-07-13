## Getting Started

Download the Arduino IDE (google "Arduino software").

*For Windows, download the one that says "Windows installer."

*Note: In the Arduino IDE, the check mark in the top left corner is the verify button and is like the compile button in other IDEs.

## Libraries

Open the Arduino IDE. Up at the top, next to "edit", click on "sketch," hover over "include library," click on "manage libraries." You can search in the upper right hand corner.

These are the libraries you need to install:
  * Adafruit Neopixel

*Note: You can also see which libraries you need by clicking the verify button and checking the message at the bottom if it fails. 

## Programming The Board

Once you have everything downloaded and set up, plug in your Arduino board.
  * Open what you want to program your board with in the Arduino IDE 
  * Tools -> board -> Arduino nano 
  * Tools -> processor -> ATmega168
  * Tools -> port -> COM7 (That's what mine was. If you can't figure out which one it is, disconnect the board, check the ports to see which one disappeared, then reconnect it and select that port)
  * Click upload (the arrow pointing right in the top left corner)
  * At the bottom, it will give you a message saying whether or not it was successful. 


