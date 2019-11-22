Welcome to the javascript API 3dRudder!

# SDK

## Properties
* **host**[string]: _url of server_ (localhost)
* **port**[integer]: _port of server_ (15698)
* **schemeWs**[string]: _scheme of websocket_ (ws/wss)
* **autoReconnect**[bool]: _auto reconnection_ (false)
* **autoReconnectInterval**[integer]: _time to try to reconnect in ms_ (5s)
* **discovery**[bool]: *use the discovery to connect on server* (false)
* **ERROR**[array]: ```["Success", "Not connected", "Fail", "Incorrect command", "Timeout", "DeviceNotSupported", "DeviceInitError", "ValidationError", "ValidationTimeOut", "Not ready", "FirmwareNeedToBeUpdated", "NotInitialized", "NotSupported", "DashboardInstallError", "DashboardUpdateError"]```
* **STATUS**[array]: ```["No status", "No foot stay still", "Initialisation", "Put your feet", "Put second foot", "Stay still", "In use", "Frozen"/*253*/, "IsNotConnected"/*254*/]```
* **AXES**: ```{LeftRight: 0, ForwardBackward: 1, UpDown: 2, Rotation: 3}```
* **controllers**[[controller](#controller)]: _4 controllers max_
* **uid**[integer]: _user identifier_ (it's the socketId)
* **version**[integer]: _version of SDK_
* **numberConnected**[integer]: _number of 3dRudder connected_

## Functions
* **init**: _initialize the SDK, this is the first function to call_
* **getStatusString**(status[integer]): _get the status in string format_ (see above STATUS)
* **getErrorString**(error[integer]): _get the error code in string format_ (see above ERROR)
* **startDiscovery()**: Start discovery for 3dRudder network
* **stopDiscovery()**: Stop discovery for 3dRudder network
* **stop**: _stop the connection with the server_

## Events
* **init**
```javascript
SDK.on('init', function(e) {
});
```
```json
e:{"uid":111,"version":"101","numberConnected":1}
```
* **connectedDevice**
```javascript
SDK.on('connectedDevice', function(device) {
});
```
```json
device:{"port":0,"connected":"true","firmware":1382}
```
* **Main loop** each 20ms (broadcast):
```javascript
SDK.on('frame', function(frame) {
});
```
```json
frame :{
    "controllers":[  
      {  
         "axis":{"pitch":0.0,"roll":0.0,"updown":0.0,"yaw":0.0},
         "connected":true,
         "mode":5,
         "sensors":[0,0,6,11,1],
         "status":3
      },
      {"connected":false},
      {"connected":false},
      {"connected":false}
    ]   
}
```
* **frozen**
```javascript
SDK.on('frozen', function(device) {
});
```
```json
device:{"port":0,"freeze":"true"}
```
* **hidden**
```javascript
SDK.on('hidden', function(device) {
});
```
```json
device:{"port":0,"hide":"false"}
```
* **playedSound**
```javascript
SDK.on('playedSound', function(device) {
 console.log(`device port ${device.port} error ${this.getErrorString(device.code)}`);
});
```
```json
device:{"port":0,"code":"0"}
```
* **playedSoundTones**
```javascript
SDK.on('playedSoundTones', function(device) {
 console.log(`device port ${device.port} error ${this.getErrorString(device.code)}`);
});
```
```json
device:{"port":0,"code":"0"}
```
* **discovery** (urls)
  
```javascript
SDK.on('discovery', function(urls) {
  for (i in urls)
    console.log(`ip ${urls[i].ip} name ${decodeURIComponent(escape(urls[i].name))}`)
});
```
* **end** (close)
```javascript
SDK.on('end', function() {
});
```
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
* **axesParam**[Object]: _the axesparam object
  * roll2YawCompensation: 0.15 by default, usefull if you need to compensate the movement in right/left when you rotate
  * nonSymmetricalPitch: true by default, usefull if you put your foot in back
  * curves:
    * **leftright**: ```{deadzone: 0.0, xSat: 1.0, exp: 1.0}```
      * __Deadzone__: zone centered around the 0.0 of the curve and returning 0.0 for any output of the 3dRudder. The number you set here is a percentage of the Sensivity
      * __Sensitivity__: percentage of the maximum physical value that the 3dRudder can return. Entering 0.8 for instance means you want the user to go 80% of the 3dRudder maximum physical angle to reach the full value
      * __Exp__: the exponent of the curve (by default 1 = linear). 
    * **forwardbackward**: ```{deadzone: 0.0, xSat: 1.0, exp: 1.0}```
    * **updown**: ```{deadzone: 0.0, xSat: 1.0, exp: 1.0}```
    * **rotation**: ```{deadzone: 0.0, xSat: 1.0, exp: 1.0}```

## Functions
* **setCurves(curves)**:
  * curves[Object]: _value of curves_
* **setCurve(axis, curve)**:
  * axis[CURVE]: _type of axis (yaw, pitch, roll, updown)_
  * curve[Object]: _value of curve {deadzone, xSat, ySat, exp}_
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

## Events
* **status**
```javascript
var controller = SDK.controllers[0];
controller.on('status', function(status) {
 console.log(` device ${this.port} status: ${SDK.getStatusString(status)}`);
});
```
* **frozen**
```javascript
controller.on('frozen', function(code, freeze) {
});
```
* **hidden**
```javascript
controller.on('hidden', function(code, hide) {
});
```
* **playedSound**
```javascript
controller.on('playedSound', function(code) {
 console.log(` error ${this.getErrorString(code)}`);
});
```
* **playedSoundTones**
```javascript
controller.on('playedSoundTones', function(code) {
});
```