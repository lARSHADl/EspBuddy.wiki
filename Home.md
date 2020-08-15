Welcome to the **EspBuddy **wiki!


**Working : **
**EspBuddy **is a program/script that monitor the current battery level of a laptop and and compare it with the user defiend values, if the battery percentage is low then it send a http request to turn on the relay that powers the charger and stop it at a desired value,

The main aim is to protect the battery from overcharging and overdischarge !

Its uses wifi as a communication medium.

requirements:
1. Easyesp loaded on nodemcu or Esp8266([link](https://www.letscontrolit.com/wiki/index.php/ESPEasy))
2. Python
3. Python libraries ( use pip install -m requirements.txt) 

To-Do:
Add a Gui interface!
Using an Encrypted protocol. 

[Wifi communication](https://circuits4you.com/wp-content/uploads/2019/01/ESP8266-Connect-to-WiFi.png)
![Relay wiring diagram](https://i0.wp.com/randomnerdtutorials.com/wp-content/uploads/2019/12/relay-esp8266-wiring.png?ssl=1)