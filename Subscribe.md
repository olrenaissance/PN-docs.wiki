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