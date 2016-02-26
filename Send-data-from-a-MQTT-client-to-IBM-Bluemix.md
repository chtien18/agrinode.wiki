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

### Node Red application on IBM Bluemix

#### Requirement: you may have a [Bluemix account](https://console.ng.bluemix.net/)
1. login to your Bluemix account

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/25150934482/in/datetaken/" title="2016-02-23"><img src="https://farm2.staticflickr.com/1666/25150934482_d1d398f24a.jpg" width="500" height="281" alt="2016-02-23"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

2. Create a Node Red application

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/24973630960/in/datetaken/" title="2016-02-25 (1)"><img src="https://farm2.staticflickr.com/1443/24973630960_0c0b223a50.jpg" width="500" height="281" alt="2016-02-25 (1)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/25269216795/in/datetaken/" title="2016-02-25 (2)"><img src="https://farm2.staticflickr.com/1567/25269216795_cca03769b0.jpg" width="500" height="281" alt="2016-02-25 (2)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/25176085621/in/datetaken/" title="2016-02-25 (3)"><img src="https://farm2.staticflickr.com/1633/25176085621_92f60a29dc.jpg" width="500" height="281" alt="2016-02-25 (3)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/24901554749/in/datetaken/" title="2016-02-25 (4)"><img src="https://farm2.staticflickr.com/1720/24901554749_2b0dc1cb1a.jpg" width="500" height="281" alt="2016-02-25 (4)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

Your app will be created on the link http://"your-app_name".mybluemix.net. In my case, my app is available on [http://agrinode.mybluemix.net/](http://agrinode.mybluemix.net/). To build your application, drag the function blocks on the left side then drop them to the workspace (similar to [Bitreactive](http://bitreactive.com)).
To access Node Red workspace (figure below), just type the link: [http://agrinode.mybluemix.net/red](http://agrinode.mybluemix.net/red) on your browser.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/127809747@N05/25150950952/in/datetaken/" title="2016-02-23 (1)"><img src="https://farm2.staticflickr.com/1542/25150950952_0c9f5d0fed.jpg" width="500" height="281" alt="2016-02-23 (1)"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>

By default, IBM does not lock your Node Red workspace. You can lock the workspace by defining "user name" and "password" in parameter environment (inside your Bluemix account).

In the figure above, I build 2 flow. The first flow is to subscribe the topic "agrinode" to receive data (MQTT block), then shows data via debug block and put data to database (via MongoDB block). the second flow is to query data from database and export data to HTML page [http://agrinode.mybluemix.net/data](http://agrinode.mybluemix.net/data).

