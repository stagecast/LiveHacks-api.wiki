![Livehacks picture](https://github.com/stagecast/api/blob/master/wiki/pictures/livehacks.png)

### Welcome! 
Use the sidebar to the right to see all topics --------------------------------------------------------------------->
***

# LiveHacks
On this page you will find LiveHacks specific things!
***

## Launch your own moment in the Stagecast app
See the guide under *[Stagecast platform guide](https://github.com/stagecast/api/wiki)* in the sidebar to the right on how to launch your own moment.

You might want to check the format of the html-moment already if you plan to test it in the Stagecast application. A boilerplate is found [here](https://github.com/stagecast/api/tree/master/html-moments).

***
## Twitch APIs
Twitch is the number 1 streaming platform for gaming. 

If you don't know what twitch is, check it out [here](https://www.twitch.tv/).

You find their APIs [here](https://dev.twitch.tv/).

***
## Discord APIs
You might want to use the Discord APIs to build something nice!

Check out their APIs [here](https://discordapp.com/developers/docs/intro)

***
## Use of web socket

There is a Stagecast web socket connection that can be used during the hack. 

### Stagecast web socket API
Follow the instructions below for an example. 

#### Sending messages to a channel
Connect a web socket to the server endpoint at ws://stagecast.se/api/events/{channel_name}/ws
(where {channel_name} is something unique or something shared with others)

Example using wscat (npm install -g wscat) to connect to the channel livehacks_test:

    $ wscat -c ws://stagecast.se/api/events/livehacks_test/ws 
    
    connected (press CTRL+C to quit)
    > „hello world!“
    >

#### Receiving messages to a channel
Connect a web socket to the server endpoint at ws://stagecast.se/api/events/{channel_name}/ws?x-user-listener=1 (where {channel_name} is something unique or something shared with others)
Example using wscat (npm install -g wscat) to connect to the channel livehacks_test (pretending someone is sending the message above)

    $ wscat -c ws://stagecast.se/api/events/livehacks_test/ws?x-user-listener=1 
    
    connected (press CTRL+C to quit)
    < {„from“:“78.72.157.99“,“msg“:“hello world!“}
    >

#### See example
Go to -> *[html-moment-example](https://github.com/stagecast/api/tree/master/html-moments/html-moment-example)* and look at the example project provided. It uses a web socket connection to send gyro-data from the phone to a node server.
***


## Voice controlled devices

There are a couple of Alexa voice controlled devices available. Resources around Alexa can be found [here](https://github.com/stagecast/api/blob/master/voice-controlled-devices/README.md).
***
## iBeacons
There are a couple of iBeacons available during the hackathon. Instructions and an example iOS application to position the phone can be found in the *iBeacons* folder above.

We have three bluetooth beacons from kontakt.io that can be used for your project. Ask anyone in the LiveHacks team to get them. The beacons are called Markus, Daniel and Magnus. 

### Where to start
Documentation for the bluetooth beacons can be found [here](https://developer.kontakt.io/rest-api/api-guides/quickstart/). 

### Example project
There is an example iOS project that is positioning the phone related to the position of the beacons. See *example-iBeacons* for the iOS project [here](https://github.com/stagecast/api/tree/master/iBeacons).

***
## Hardware list
The hardware provided is found at the hardware station. Below is a list with some of the things you will find.

- 2 Arduino starter kits including some motors and sensors, see Arduino project book for all details.
- 1 Raspberry Pi and a webcam;
- 1 Kinect (1st version).
- 3 Wifi shields;
- 1 Bluetooth sheild;
- Addressable LED strips;

Look at the hardware station for more things.





