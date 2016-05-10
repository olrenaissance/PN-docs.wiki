# Protocol

When it comes to subscribing to messages, PubNub is protocol agnostic. With PubNub you can use various protocols on your client to subscribe to messages, such as polling, long polling, http streaming, and WebSocket.

HTTP Long-polling is a technique used to push updates to a web client. A connection is held open between the web client and the web server so that when the server has new information it can push it to the client. That connection is then closed. A new connection is then established between the client and the server and then wait for another update from the server.

HTTP Streaming is a similar technique but instead of closing the connection after an update is received the connection is maintained. This is a truly persistent connection that will only drop due to network problems or through user action e.g. navigating away from a web page.

HTTP Streaming appears to be a much better approach for delivering a true real-time web experience so why would anybody choose to use long-polling?

PubNub is also supporting the full RFC 6455 Support for [PubNub WebSocket](https://github.com/pubnub/pubnub-api/tree/master/websocket). PubNub WebSockets enables any browser (modern or not) to support the HTML5 WebSocket standard APIs. Use the WebSocket Client Directly in your browser. 

https://www.pubnub.com/blog/2013-09-20-how-pubnub-takes-websockets-to-the-next-level/

# Subscribing 

What’s the maximum number of messages I can receive?
There is no limitation in the number of messages an application subscribing to a channel can receive, and there is and no limitation either in the bandwidth available for this application to retrieve the data.

Is there a limit to the number of channels my application can subscribe to?
There is no limit in the number of channels your application can subscribe to. Any application can subscribe to as many channels as needed.

What happens if no application is subscribing to data being published?
Data published to a channel is placed in a FIFO message queue (First In, First Out). The size of the queue is 100 messages. If publishing passes 100 messages, older messages overflowing the queue are discarded.
To avoid loss of data resulting from channel management, we recommend the use the Storage and Playback add-on. For details on storage, see Section 2.3 Data storage.

What happens if a device subscribing to a channel gets abruptly disconnected?
PubNub provides an auto-reconnect message catch up mechanism.
After a subscribed client has experienced a network disconnect (e.g. a mobile device lost cellular or Wifi signal), it is automatically reconnected to PubNub Data Stream Network when it comes back online. Messages published during the period of disconnect are delivered instantly to the subscribing client. If more than 100 messages were published during the disconnect, only the last 100 messages are delivered.

PubNub service includes an auto-reconnect message catch up mechanism to ensure that published messages are not lost.
A subscribed client that experiences a network disconnect (e.g. a mobile device losing signal or switching from 3G to/from WiFi), is automatically reconnected to PubNub. Any messages published during the period of disconnect are delivered instantly to the subscribed client. 

The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded.
It is necessary to prevent yourself from getting a "Message Too Large" gateway response by ensuring you are not going to be sending too large of payloads on a per-message basis.