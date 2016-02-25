### Overview

This demo describes how to send data from a MQTT client (Raspberry Pi, PC,..or any device supports java) to IBM Bluemix by using Node Red platform.

In this work, I will develop two applications: a MQTT publisher and a MQTT subscriber.
For the publisher: I will use Bitreactive platform to create a java application that runs on Raspberry Pi or PC. It will send a String (JSON format) to MQTT broker (mqtt:blocks2.bitreactive.com) at topic "agrinode".
For the subscriber: I will use Node Red to build an application which subscribes "agrinode" topic. This app will run in IBM Bluemix.

### MQTT client application

This app is built on Bitreactive. The figure below shows blocks of this app.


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