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

#### You can import my Node Red code into you Node Red workspace

`[{"id":"fae9da5d.051628","type":"mongodb","hostname":"ds055190.mongolab.com","port":"55190","db":"IbmCloud_hu0d1pt5_9pblv8b9","name":"agrinode01_data"},{"id":"989f17e0.6760e8","type":"mqtt-broker","z":"","broker":"blocks2.bitreactive.com","port":"1883","clientid":"","usetls":false,"verifyservercert":true,"compatmode":true,"keepalive":"15","cleansession":true,"willTopic":"","willQos":"0","willRetain":null,"willPayload":"","birthTopic":"","birthQos":"1","birthRetain":"false","birthPayload":""},{"id":"82f5037e.7d0b","type":"http response","z":"434562cd.bcba9c","name":"data out","x":752.0000152587891,"y":400,"wires":[]},{"id":"948e961f.6b7168","type":"mqtt in","z":"434562cd.bcba9c","name":"agrinode","topic":"agrinode","broker":"989f17e0.6760e8","x":94,"y":182,"wires":[["7b174405.84e8bc"]]},{"id":"f269759d.0d9688","type":"debug","z":"434562cd.bcba9c","name":"debug","active":true,"console":"false","complete":"payload","x":753,"y":168,"wires":[]},{"id":"df2f1703.20d0e8","type":"function","z":"434562cd.bcba9c","name":"add timestame","func":"var d=new Date();\nvar n=d.getTime();\nmsg.payload.d.Time=n;\nreturn msg;","outputs":1,"noerr":0,"x":484,"y":186,"wires":[["f269759d.0d9688","91724263.6e8dc"]]},{"id":"6542b901.9abd48","type":"http in","z":"434562cd.bcba9c","name":"data web service GET","url":"/data","method":"get","swaggerDoc":"","x":120,"y":385,"wires":[["44b88149.bb478"]]},{"id":"44b88149.bb478","type":"function","z":"434562cd.bcba9c","name":"update payload","func":"if ((typeof msg.payload.start == \"string\") && (typeof msg.payload.end == \"string\")) {\n\tvar stt = parseInt(msg.payload.start);\n\tvar edd = parseInt(msg.payload.end);\n\tmsg.payload =   {\n    \t\"payload.d.time\": {$gt: stt, $lt: edd}\n    };\n} else {\n\tmsg.payload = {};\n}\nreturn msg;","outputs":1,"noerr":0,"x":337,"y":391,"wires":[["20c9f453.df360c"]]},{"id":"7b174405.84e8bc","type":"json","z":"434562cd.bcba9c","name":"","x":296,"y":184,"wires":[["df2f1703.20d0e8"]]},{"id":"20c9f453.df360c","type":"mongodb in","z":"434562cd.bcba9c","service":"MongoLab-v7","mongodb":"fae9da5d.051628","name":"mongodb query","collection":"agrinode01_data","operation":"find","x":525.8957977294922,"y":394.8888854980469,"wires":[["82f5037e.7d0b"]]},{"id":"91724263.6e8dc","type":"mongodb out","z":"434562cd.bcba9c","service":"MongoLab-v7","mongodb":"fae9da5d.051628","name":"","collection":"agrinode01_data","payonly":true,"upsert":false,"multi":false,"operation":"store","x":736,"y":262,"wires":[]}]`

### Video

<iframe width="560" height="315" src="https://www.youtube.com/embed/_8UYh07ZU3c" frameborder="0" allowfullscreen></iframe>