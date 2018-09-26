Welcome to the MultiLearningPlatform wiki!
> Now, We are going to learn how to make live video streaming using websocket with Glassfish Server 4.0 combine in JAVA and JavaScript. Let's Get Started!
To follow along some requirements are:
* Glassfish Server 4.0 installed.
* Java 7 or Java 8 which supports Websocket API

## Concept to conduct Live Video Streaming.
### As, there are three ways of live video Streaming:
There are mainly three types of live streaming:
1.	UniCast:
It is the one to one communication just as one to one chat sytem.

2.	BroadCast:
It is the way of transferring data to all the clients of different group either they are connected or not. This mechanism increase server latency to transmit data to all clients. Generally it is found in TV or Broadband radio.
3.	Multi-Cast:
It is the way of transfer data in the specific group of users connected. It is efficient than Broadcast since, broadcast transmit data to different mulitcast group but it transfer data to those who are connected to the particular session or group.

### As, we are performing continous chunk of video rendering technique to perform live video streaming. Don't worry if you not understand it, later we will discussed it.
### [Why websocket is Better than HTTP?](https://stackoverflow.com/a/14711517/7338066)
* In short websocket does not close connection once opened on both sides and really usefull to continous data transfer.
* It also supports large amount of data fastly transfer than HTTP protocol with low [Latency](https://en.wikipedia.org/wiki/Latency_(engineering)).

Steps to perform Live Video Streaming:
1.    At first take the video of webcam of sender end.
2.    We use [MediaStreamRecorder] API for recording of video of certain chunk.
3.    Then, Once the Websocket connection is established then we send the chunk of video in form of blob and send to through the websocket.
> Blobs allow you to construct file like objects on the client that you can pass to apis that expect urls instead of requiring the server provides the file. See [here](https://www.javascripture.com/Blob)
4.   In sender end we receive the blob through [JavaScript Websocket](https://www.linode.com/docs/development/introduction-to-websockets/) and with the help of [WebRTC](https://en.wikipedia.org/wiki/WebRTC) we convert blob into video url and play in Browser.
5.    <b> The above steps are repeatedly perform to perform live video streaming.
## Don't be confuse on above steps we can clearly understand on the following code.



