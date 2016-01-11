## Build an IoT application with Kura and Bitreactive


### Overview

IoT - Internet of Things is the hot topic on the internet technology industry. [Gartner, Inc.](http://www.gartner.com/newsroom/id/3165317) forecasts that 6.4 billion connected things will be in use worldwide in 2016, up 30 percent from 2015, and will reach 20.8 billion by 2020. In 2016, 5.5 million new things will get connected every day.

Many companies provided  IoT platforms to support people develop their own applications easily and fastly. It is hard to choose the right platform for the IoT applications. You can check out this post [(5 things to get started on the Internet of… Things)](https://www.eclipse.org/community/eclipse_newsletter/2014/october/article1.php) before choosing hardware and software platform.

To get started on Internet of Things, I choose the Open-hardware platform [(Raspberry Pi)](http://raspberrypi.org) to develop my project - Agrinode. I use Raspberry Pi as a Gateway that collects sensor data and send data to the cloud.  The picture below shows system architecture:

![Agrinode - System Architecture](https://41.media.tumblr.com/523a8bd4c98c2503239ed5f80e4786c8/tumblr_inline_o0lg5fe4mj1tiuq7a_540.jpg)

Raspberry Pi will work as a Gateway by installing Kura. [It comes with I/O services, Data services, Cloud Services, Remote Management, Networking, Watchdog Service, Web administration interface.  It also offers OSGI bundle to simplify the management of network configurations, the communication with IoT servers, and the remote management of the gateway.](http://eclipse.github.io/kura/doc/intro.html)

I am also woking on [Bitreactive - Professional tool to build robust IoT applications](http://bitreactive.com). To build an app, you simply drag and drop Reactive Blocks, then connect them. Finally, you build and deploy the application into Raspberry Pi via Kura.

Bitreactive is very similar to [Matlab](http://mathworks.com) which is my favorite software. That is why I am interested in Bitreactive.

### Very basic demo: blink LED

To get started, the first thing you need to do is to install and set up the Bitreactive Development Environment on Eclipse (just follow this tutorial: [Developing Kura Applications](http://reference.bitreactive.com/reference/develop-kura-app.html#requirements). 
After installing Bitreactive you need to click on <set as target platform> and notice the file reactiveblockslibraries.dp - you will upload this file to Kura later.</set>

![bitreactive](https://41.media.tumblr.com/8ab0c79e33195bc3db5d3f9f16aec0cf/tumblr_inline_o0lg5fv9yJ1tiuq7a_540.jpg)

To create a Bitreactive application click on `Create new project..` -> `Create new block..` -> Go to `Libraries` to drag and drop Blocks. [(Just follow the Hello World tutorial on the official website)](http://reference.bitreactive.com/tutorials/hello-world.html) to see how to create the Bitreactive project.

The picture below shows the simple project that turn on the LED connected on pin 16 of Raspberry Pi.

![Agrinode](https://farm2.staticflickr.com/1557/23894408479_82ea3c0c19.jpg)

Expand the project: Blink the LED.
You need to use the `Timer Periodic` to generate the toggle time in some milliseconds.

![Agrinode project](https://farm2.staticflickr.com/1480/23966779790_1d32ed6383.jpg)

After building the project without error. Bitreactive will create *.dpp file. Then right click -> choose `Quick build` to create *.dp file - for example: LEDdemo.dp (this file will be install to Raspberry Pi via Kura).

Finally, deploy the app to Raspberry Pi:
Make sure you have installed Kura on Raspberry Pi (check this link to see how: [Raspberry Pi Quick Start](http://eclipse.github.io/kura/doc/raspberry-pi-quick-start.html)). Open the Kura’s web console of your Raspberry Pi -> go to `Packages` on the left menu ->install two files (`reactiveblockslibraries.dp` and `LEDdemo.dp`) -> Enjoy your work :)

![Agrinode project](http://reference.bitreactive.com/reference/images/tutorial/kura-deploy-packages.jpg)

Check this link ([Configurable Kura Application](http://reference.bitreactive.com/tutorials/kura-tutorial.html)) for upgrading this demo: change the periodic time via Kura and send the LED status to MQTT broker.
 
### Video

Check out my video for the very basic Kura and Bitreactive tutorial:

https://youtu.be/yeNBW3GE70o?list=PLtV11zT0dmmlL1uSuAvzgYuV5b0W2lUiu