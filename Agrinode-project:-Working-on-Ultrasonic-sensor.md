### Purpose

This work aims to connect an ultrasonic sensor to a Raspberry Pi. and then, Raspberry Pi sends sensor data to IBM Bluemix.
There are many ways to connect a device to IBM Bluemix such as IBM IoTF (IBM Internet of Thing Foundation), http protocol, MQTT...(as picture below)

![bitreactive and bluemix](http://www.bitreactive.com/wp-content/uploads/2015/07/remix-3_key.png)

_Source: [Bitreactive Blocks for IBM Bluemix - www.bitreactive.com](http://www.bitreactive.com/reactive-blocks-for-ibm-bluemix/)_

This work describes how to connect a Raspberry Pi to Bluemix via MQTT protocol (using Bitreactive broker).


### List of devices
1. Ultrasonic sensor: HC SR04
2. Resistor: 1K, 2K
3. Raspberry pi 2

### Ultrasonic sensor

Ultrasonic sensors are designed to sense object proximity or range using ultrasound reflection, to calculate the time it takes to reflect ultrasound waves between the sensor and a solid object.

A basic ultrasonic sensor consists of one or more ultrasonic transmitters, a receiver, and a control circuit. The transmitters emit a high-frequency ultrasonic sound, which bounce off any nearby solid objects. Some of that ultrasonic noise is reflected and detected by the receiver on the sensor. That return signal is then processed by the control circuit to calculate the time difference between the signal being transmitted and received.

The HC-SR04 Ultrasonic sensor has four pins: ground (GND), Echo Pulse Output (ECHO), Trigger Pulse Input (TRIG), and 5V Supply (Vcc). We power the module using Vcc, ground it using GND, and use Raspberry Pi to send an input signal to TRIG, which triggers the sensor to send an ultrasonic pulse. The pulse waves bounce off any nearby objects and some are reflected back to the sensor. The sensor detects these return waves and measures the time between the trigger and returned pulse, and then sends a 5V signal on the ECHO pin. (However, the input pin on the Raspberry Pi GPIO is rated at 3.3V. Sending a 5V signal into that unprotected 3.3V input port could damage your GPIO pins, which is something we want to avoid! We’ll need to use a small voltage divider circuit, consisting of two resistors, to lower the sensor output voltage to something our Raspberry Pi can handle.)

[Learn more on:http://www.modmypi.com/](http://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi)

### Sketch

![hc sr04 connection](https://www.modmypi.com/image/data/tutorials/hc-sr04/hc-sr04-tut-2.png)



TriggerPin --> 16 GPIO

EchoPin --> 18 GPIO

### Bitreactive blocks
![ultrasonic demo](https://farm2.staticflickr.com/1661/24665763629_507c6d5729.jpg)

`With this blocks sketch. The bundles are installed to Raspberry Pi but they are not active. (as shown in figure below).`

![bundle](https://farm2.staticflickr.com/1580/24694472819_95a43e2068.jpg)

### Video

**Part 1: Ultrasound sensor test**

[https://youtu.be/3vXT4y9YDlA](https://youtu.be/3vXT4y9YDlA)

This video show the work on connecting Ultrasound sensor to Raspberry Pi 2 using [Bitreactive](http://bitreactive.com) platform.

**Part 2: Publish data to IBM Bluemix via MQTT**



### References:
1. http://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi
2. http://www.robot-electronics.co.uk/htm/srf05tech.htm
3. http://www.bitreactive.com/kura-makes-the-iot-car-configurable/