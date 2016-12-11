#  MQQT-Protocol Instructions

In this assignment we will describe what MQQT protocol is and how it is used. This will allow for you to communicate using MQQT.  MQQT is the protocol used for the Internet of Things. It stands for Message Queuing Telemetry Transport.  MQQT protocol is designed for small devices and allows for one device to communicate to many devices and many devices will be able to communicate to one.  This protocol is a standard developers have created. It is a certain pathway that one device takes to communicate.
After the instructions you should be able to communicate your raspberry pi with another raspberry pi.
### In MQQT protocol there are four components:
1.)	Publisher: the device or person using device that is communicating a message

2.)	Subscriber: the device or person receiving the message

3.)	Topic: both can only communicate if they have the same topic

4.)	The broker: the broker will identify which device transmits and which device will receive the message- for this instruction we will eliminate the broker

### *Think about each of these components as magazine subscription. One magazine company (publisher) we send out magazines. There may be people who would like to receive these magazines (subscriber). How can the subscriber know that they are receiving the right magazine? Well, if both the publisher and subscriber know the common topic they can easily send out and receive the wanted magazines. 
# Components to set up:
1.)	2 or more: Raspberry Pi Computers (one will communicate with the other)
2.)	Windows laptop or computer
3.)	Putty Configuration- used to communicate with raspberry pi
4.)	The common connection of wifi between both your laptop and raspberry pi

# Set Up Procedure

Open up PuTTy using the IP address of your raspberry pi

*There was a portion of the code that did not work. The broker was unable to established, even though this happen you can still connect to another raspberry pi. Just follow the code below and we will explain when the code stopped working.

Type: cd mosquito (gets you into mosquito directory)

Then Type: wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key (downloads the file saving

it into the directory)

Then type: sudo apt-key add mosquitto-repo.gpg.key (which gives you administrative power to add to

our mosquito)

The type: cd /etc/apt/sources.list.d/ (which brings us to a new directory)

Then type: sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list (gives administrative

power to save this “Jessie list” into the directory)

When you are prompted to continue type: Y (for yes) this gives permission to send and receive messages

Then type: sudo apt-get install mosquitto git python-pip (many people had problems during this step, if

you have problems, continue without mosquito which is our broker.)

***These are the steps you would use to continue if the broker had been working:

service mosquitto status

ps -ef | grep mosq

netstat -tln | grep 1883

sudo pip install paho-mqtt***

###Regardless if the above worked to bring us back to the directory you need to be in type: 

cd /home/pi/mosquitto

Type: git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi (downloads this file)

Then type: cd MQTT_Broker_On_Raspberry_Pi (this brings us to the broker directory enabling us to

become publisher or subscriber)

Then type: nano publisher.py (this give us administrative privileges to become publisher)

In publisher.py: you will have different variables in different colors. Here you will create a topic. In the

MQTT_TOPIC= section you will create a topic name that the subscriber will also use. This places you in

the same “chat room”

Then in: MQTT_MSG = you are able to type your message. Ex. “Hello!”

Now Exit using Ctrl X.

When prompted to save type: Y

Now type: nano subscriber.py (this makes you the subscriber)

The multicolored screen will come back as file: subscriber.py

There, make sure the topic is the same as the subscriber who you are subscribing to

Now by typing: Ctrl X

And typing Y to save after being prompted you would be about to communicate with another raspberry

pi

After when you type:

python subscriber.py

python publisher.py

you will be subscribing to the Topic



# Summary and FAQ:
After completion of these steps it should be possible to communicate with another device. MQQT protocol is a standard. Many people and industries use this same protocol in their computing as well. Now you have a bit of a more understanding into how they are done. Everything you do on a computer was once created by an individual. We would not have what we have today without people with this vast understanding. 
## Remember:
-We did not end up using the broker

-Right clicking is the way to paste

-The correct way to connect your computer to raspberry pi
### Questions:
Is it necessary to have more than one raspberry pi?
### Answer:
 No, this process can be done alone. The idea of messaging another person is limited though. It is possible to be done if you create a second window of the raspberry pi and make one the publisher and one the subscriber. 
