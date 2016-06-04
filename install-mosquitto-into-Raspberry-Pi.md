*** Installing the MQTT  “mosquitto”

`sudo wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key`

`sudo apt-key add mosquitto-repo.gpg.key`

`cd /etc/apt/sources.list.d/`

`sudo wget http://repo.mosquitto.org/debian/mosquitto-wheezy.list`

`sudo apt-get update`

`sudo apt-get install mosquitto`

mosquitto – the MQTT broker (or in other words, a server)
mosquitto-clients – command line clients, very useful in debugging
python-mosquitto – the Python language bindings

`sudo apt-get install mosquitto mosquitto-clients python-mosquitto`

As is the case with most packages from Debian, the broker is immediately started.  Since we have to configure it first, stop it.

`pi@RedPi ~ $ cd`

`pi@RedPi ~ $ git clone https://github.com/owntracks/tools mosquitto`

`pi@RedPi ~ $ cd mosquitto`

`pi@RedPi ~ $ sudo ./mosquitto-setup.sh`

`pi@RedPi ~ $ sudo vi /etc/mosquitto/conf.d/mosquitto.conf`

`(Remove double slashes in last 4 lines, change server.crt to RedPi.crt and server.key to RedPi.key in last 3 lines)`

`sudo /etc/init.d/mosquitto start`

`pi@RedPi ~ $ mosquitto_sub -h localhost -v -t "\$SYS/#"`

*** Configuring and Starting the Mosquitto Server

Open the file as follows:

'sudo nano /etc/mosquitto/mosquitto.conf'

Now your /etc/mosquitto.conf files should look like:

`# Place your local configuration in /etc/mosquitto/conf.d/`
`#`
`# A full description of the configuration file is at`
`# /usr/share/doc/mosquitto/examples/mosquitto.conf.example`

`pid_file /var/run/mosquitto.pid`

`persistence true`
`persistence_location /var/lib/mosquitto/`

`log_dest topic`


`log_type error`
`log_type warning`
`log_type notice`
`log_type information`

`connection_messages true`
`log_timestamp true`

`include_dir /etc/mosquitto/conf.d'`

*** Starting the Mosquitto Server

`sudo /etc/init.d/mosquitto start`

*** Referrence

http://www.switchdoc.com/2016/02/tutorial-installing-and-testing-mosquitto-mqtt-on-raspberry-pi/

https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=125532