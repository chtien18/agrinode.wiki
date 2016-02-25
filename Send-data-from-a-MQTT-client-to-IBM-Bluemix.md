### Overview

This demo describes how to send data from a MQTT client (Raspberry Pi, PC,..or any device supports java) to IBM Bluemix by using Node-Red platform.

In this work, I will develop two applications: a MQTT publisher and a MQTT subcriber.
For the publisher: I will use Bitreactive platform to create a java application that runs on Raspberry Pi or PC. It will send a String (JSON format) to MQTT broker (mqtt:blocks2.bitreactive.com) at topic "agrinode".
For the subcriber: I will use Node Red to build an application which subcribes "agrinode" topic. This app will run in IBM Bluemix.
