### Overview

This demo describes how to send data from a MQTT client (Raspberry Pi, PC,..or any device supports java) to IBM Bluemix by using Node Red platform.

In this work, I will develop two applications: a MQTT publisher and a MQTT subscriber.
For the publisher: I will use Bitreactive platform to create a java application that runs on Raspberry Pi or PC. It will send a String (JSON format) to MQTT broker (mqtt:blocks2.bitreactive.com) at topic "agrinode".
For the subscriber: I will use Node Red to build an application which subscribes "agrinode" topic. This app will run in IBM Bluemix.

### MQTT client application

This app is built on Bitreactive. It sends a JSON string to MQTT broker at the topic "agrinode".
The figure below shows blocks of this app.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/25255452345/in/dateposted-public/" title="2016-02-25"><img src="https://farm2.staticflickr.com/1685/25255452345_c4fecf00ed.jpg" width="500" height="356" alt="2016-02-25"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

In the figure, the block "Timer Periodic" will define trigger time to send data (5 second is default value). After the timeout, a MQTT message will be created by the function "createMessage". It will be the input for block "Robust MQTT" which is used to publish MQTTmessage to a broker (blocks2.bitreactive.com). To use this block, you need to define broker in function "mqttParameters".

### Node Red application on IBM Bluemix

#### requirement: you may have a [Bluemix account](https://console.ng.bluemix.net/)
1. login to your account
2. Create an application

### Completed code on Component.java

`package mqtt.client.demo.mqttclient.component;`

`import no.ntnu.item.arctis.runtime.Block;`

`import com.bitreactive.library.mqtt.MQTTConfigParam;`

`import com.bitreactive.library.mqtt.MQTTMessage;`

`import com.bitreactive.library.mqtt.robustmqtt.RobustMQTT.Parameters;`

`public class Component extends Block {`

	public Parameters mqttParameters() {

		MQTTConfigParam p = new MQTTConfigParam("blocks2.bitreactive.com");    
		return new Parameters(p, 2);
	}

	public MQTTMessage createMessage() {	
		String e="{" + "\n" + "\"d\": {" + "\n" + "\"water_level\": " + 30 + "\n" + "}" + "\n" + "}"; //JSON
		byte[] data = e.getBytes();
		MQTTMessage m = new MQTTMessage(data,"agrinode");
		m.setQoS(1);
		return m;
	}
`}`