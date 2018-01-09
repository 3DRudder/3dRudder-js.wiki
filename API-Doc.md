Welcome to the javascript API 3dRudder!

# SDK

## Properties
* **host**[string]: _url of server_ (localhost)
* **port**[integer]: _port of server_ (15698)
* **autoReconnectInterval**[integer]: _time to try to reconnect in ms_ (5s)
* **ERROR**[array]: ```["Success", "Not connected", "Fail", "Incorrect command", "Timeout", "Wrong signature", "Not ready"]```
* **STATUS**[array]: ```["No status", "No foot stay still", "Initialisation", "Put your feet", "Put second foot", "Stay still", "In use", "Extended mode"]```
* **controllers**[[controller](#controller)]: _4 controllers max_
* **uid**[integer]: _user identifier_ (it's the socketId)
* **version**[integer]: _version of SDK_
* **numberConnected**[integer]: _number of 3dRudder connected_

## Functions
* **init**: _initialize the SDK, this is the first function to call_
* **getStatusString**(status[integer]): _get the status in string format_ (see above STATUS)
* **getErrorString**(error[integer]): _get the error code in string format_ (see above ERROR)
* **stop**: _stop the connection with the server_

The functions below are also present in the controller object

* **freeze(port, freeze, callback)**:
  * port[integer]: _port's number_
  * freeze[boolean]: _value of freeze (true freeze, false unfreeze)_
  * callback[function]: _called when the server executes the 'freeze' function_
* **hide(port, hide, callback)**:
  * port[integer]: _port's number_
  * hide[boolean]: _value of hide(true freeze, false unfreeze)_
  * callback[function]: _called when the server executes the 'hide' function_
* **playSound(port, frequency, duration, callback)**:
  * port[integer]: _port's number_
  * frequency[integer]: _value of frequency(Hz)_
  * duration[integer]: _value of duration(ms)_
  * callback[function]: _called when the server executes the 'playSound' function_
* **playSoundTones(port, tones, callback)**:
  * port[integer]: _port's number_
  * tones[string]: _the format of tones is "Note OctaveNumber (Duration of Tone, Pause after Tone)"_
    * sample: ```a4(500, 0)a4(500, 0)a4(500, 0)f4(350, 0)c5(150, 0)a4(500, 0)```
  * callback[function]: _called when the server executes the 'playSoundTones' function_

# Controller

## Properties
* **SDK**[Object]: _reference of SDK_
* **port**[integer]: _number of port_
* **firmware**[integer]: _version of firmware_
* **status**[integer]: _status of controller_ (string value)
* **connected**[boolean]: _is connected_
* **freeze**[boolean]: _is frozen_
* **hide**[boolean]: _is hidden_
* **sensors**[integer[6]]: _values of 6 sensors_ (in grams)
* **axis**(each value is between -1 and 1):
  * **pitch**: _forward/backward_
  * **roll**: _right/left_
  * **yaw**: _rotation right/left_
  * **updown**: _up/down_

## Functions
* **setFreeze(freeze, callback)**:
  * freeze[boolean]: _value of freeze (true freeze, false unfreeze)_
  * callback[function]: _called when the server executes the 'freeze' function_
* **setHide(hide, callback)**:
  * hide[boolean]: _value of hide(true freeze, false unfreeze)_
  * callback[function]: _called when the server executes the 'hide' function_
* **playSound(frequency, duration, callback)**:
  * frequency[integer]: _value of frequency(Hz)_
  * duration[integer]: _value of duration(ms)_
  * callback[function]: _called when the server executes the 'playSound' function_
* **playSoundTones(tones, callback)**:
  * tones[string]: _the format of tones is "Note OctaveNumber (Duration of Tone, Pause after Tone)"_
    * sample: ```a4(500, 0)a4(500, 0)a4(500, 0)f4(350, 0)c5(150, 0)a4(500, 0)```
  * callback[function]: _called when the server executes the 'playSoundTones' function_