# Subscribing

This function causes the client to create an open TCP socket to the PubNub Real-Time Network and begin listening for messages on a specified channel. To subscribe to a channel the client must send the appropriate subscribe_key at initialization.
By default a newly subscribed client will only receive messages published to the channel after the subscribe() call completes.

A client does not have to subscribe to a channel in order to publish on that channel.

## HTTP Long-polling

When a client subscribes to PubNub, it basically registers to PubNub and awaits any new, incoming messages to be pushed. 

All it comes to subscribing to messages, PubNub is protocol agnostic. With PubNub you can use various protocols on your client to subscribe to messages.

To push any new message to a client, PubNub implements HTTP long polling. 

When a client subscribes to PubNub, it simply opens an HTTP connection to PubNub and states the channel that it wants to receive messages from. 

When a new message is delivered to PubNub on this channel, it is routed internally to the closest subscribe node and pushed to the client instantaneously. This mechanism guarantees that a message is delivered with the lowest latency (i.e. as fast as possible) to the client.

The HTTP connection is maintained by PubNub for a specified time period (timeout) as long as no new message is pushed to the client. When a message is pushed by PubNub or when the connection timeouts, the connection is closed by PubNub. 

The connection can also be closed by the client by unsubscribing to PubNub if the client is no longer interested in receiving new messages, or when the connection is dropped due to network problems from the client (e.g. no / bad coverage)

In all cases, it is up to the client to establish a new HTTP connection to subscribe to PubNub again.

## Subscribing 

What’s the maximum number of messages I can receive?
There is no limitation in the number of messages an application subscribing to a channel can receive, and there is and no limitation either in the bandwidth available for this application to retrieve the data.

Is there a limit to the number of channels my application can subscribe to?
There is no limit in the number of channels your application can subscribe to. Any application can subscribe to as many channels as needed.

## Catch-up mechanism

What happens if no application is subscribing to data being published?
Data published to a channel is placed in a FIFO message queue (First In, First Out). The size of the queue is 100 messages. If publishing passes 100 messages, older messages overflowing the queue are discarded.
To avoid loss of data resulting from channel management, we recommend the use the Storage and Playback add-on. For details on storage, see Section 2.3 Data storage.

The channel's in-memory message queue is a temporary cache that holds onto messages for up to 5 minutes and is limited to 100 messages (the most recent 100 messages). But if messages are published at a fast rate, then messages can be pushed off the queue and not be available prior to 5 minutes period.

What happens if a device subscribing to a channel gets abruptly disconnected?
PubNub provides an auto-reconnect message catch up mechanism.
After a subscribed client has experienced a network disconnect (e.g. a mobile device lost cellular or Wifi signal), it is automatically reconnected to PubNub Data Stream Network when it comes back online. Messages published during the period of disconnect are delivered instantly to the subscribing client. If more than 100 messages were published during the disconnect, only the last 100 messages are delivered.

PubNub service includes an auto-reconnect message catch up mechanism to ensure that published messages are not lost.
A subscribed client that experiences a network disconnect (e.g. a mobile device losing signal or switching from 3G to/from WiFi), is automatically reconnected to PubNub. Any messages published during the period of disconnect are delivered instantly to the subscribed client. 

The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded.
It is necessary to prevent yourself from getting a "Message Too Large" gateway response by ensuring you are not going to be sending too large of payloads on a per-message basis.

What are the implications of subscribing to the same channel as the one I'm publishing messages to?

Everyone connected to a channel will always receive all published messages regardless of who published them. Often, building an app with a single channel per room of users is the best way. To decipher the message publisher, you can include a sender_id key/value with each message.

When a message is received the value of sender_id key can be inspected to see if the message came from the subscriber - if so, then the message can be ignored by that subscriber (the publisher of the message).

Note: there is no requirement for a client to subscribe to a channel in order to publish on that channel.


My application users log on, log off and then later log on again. How do I discard queued messages from the old session?

There are two solutions to address this:

Set restore:false. This will prevent old messages from being sent to a user that logged off and back on again.
Include timestamps with published messages. Your application can ignore messages dating before a set delay.

## Message order delivery

Is the order of messages in a channel always the same as the order of published messages?

PubNub does not order messages and in general does not guarantee that they are stored or sent in the exact same order in which they are published. If your application requires messages to be processed in the same order they were published, it is recommended to add a counter/sequence field to the JSON message and use it to re-order messages when received.

From a practical standpoint, as long as the publisher sends messages at a slower rate than the consumer can receive them, you can assume with reasonable confidence that messages will be kept in order. The above also applies to messages retrieved via History API.

Are published messages guaranteed to be delivered to subscribers?

PubNub is not a guaranteed message delivery service, though we want to provide as much information as possible. For example, a Sent status code returned to the message publisher still does not guarantee that the message is delivered but it does mean that the PubNub network has received the message and has already sent it along to all currently connected subscribers.

However, there is no way to guarantee that the network connection between the subscribers and PubNub has not been interrupted. We are incrementally adding automatic features which will improve deliverability but the QoS of the last mile of connectivity is not within PubNub's control.

Subscribers with troubled connections or that were offline by intention can still retrieve missed messages.

Why does my application keep receiving blank messages from PubNub through the REST API even when there is no data?

PubNub sends back an empty keep-alive message (and a time token relative to the last message received from a client) at a certain rate. These messages do not count toward your message usage. You will only see these empty messages (which you can ignore) when using the REST API. You will not see those messages when using the PubNub client SDKs.



## Simultaneous connections
How many simultaneous connections can a connected client maintain with the PubNub server?

You can open as many connections to PubNub as your client will permit (varies with platform: web/browser, server, mobile device, embedded) but you really only need to open one connection and use our Stream Controller add-on (Channel Groups and Multiplexing) to subscribe to many different channels at the same time.




## Auto reconnect and catch up mechanism

Can I rely on PubNub's in-memory queuing mechanism to backfill historical messages?

PubNub's auto-reconnect and catchup mechanism is designed to handle brief network interruptions (e.g. driving through a tunnel, switching from WiFi to cellular, from one cell tower to another, etc.). That mechanism is effective whereby a resuming subscribe is able to deliver published messages that were missed during a dropped network connection.

The subscribe in-memory queue is volatile and serves as a high-performance message cache utilizing optimized system resources and subject to garbage collection cycles (5 to 20 minute garbage collection cycle). Hence, it cannot be used for long-term catchup purposes.

The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded. This should be kept in mind as another constraint of the in-memory queue in situations involving a fast publish scenario. If you had published more than 100 messages since the subscriber went offline you would lose messages that fell off that queue upon resuming the connection. 

To guarantee message availability via access to historical messages, we always suggest using the history API which works in tandem with an enabled Storage/Replay feature.

How can I access messages published to a channel prior to subscribing with a client?

PubNub caches up to 100 published messages in-memory. When a new client subscribes, it will by default only deliver messages that occur after the subscribe happens, even if there are existing messages in the cache. You can retrieve in-memory cached messages for a new connection by subscribing with an older TimeToken, typically for up to 5 minutes from the time messages were published.

However, historical message durability depends on the memory management status of the cluster you connect to.

## Webhooks
You can do webhook with presence (see Presence section)




# Subscribing to channels

## Single channels


## Multiplexed channels
With channel multiplexing, a client can subscribe to many channels via a single socket connection and receive messages from all subscribed channels which is automatically managed by PubNub on the server.

Can channel multiplexing invoke a callback per channel?
Yes, you can define a different callback for each channel. This requires that you invoke subscribe once for each separate callback.

Channel Multiplexing enables developers to subscribe to up to 50 single channels over a single TCP socket. On mobile devices, its easy to realize the network bandwidth and battery power savings gained from channel multiplexing.

You cannot multiplex channels of different keys into a single socket connection

How to know what channel from multiplexed channel a message is coming from 
https://www.pubnub.com/knowledge-base/discussion/304/how-do-i-know-which-channel-a-message-came-from

Yes! All the client needs to do is subscribe to the channel group, and as channels are added/removed to the channel group by whatever means, the client will receive them.

### Subscribing to duplicate channels
You are subscribing to two channels group that have a channel in common, will you receive the message from the channel that is is in common twice ? -A: No, The server response won't duplicate a message in any case, The HTTP response will include the message in the first channel group you are subscribing to. Consequently you will be able to receive the message only in the message callback linked to the first subscribe method of the channel group


## Wildcards
Yes, currently you can have up to three levels deep with your channel segment hierarchies: a.b.c

Valid wildcard channel names:

a.*
a.b.*
a.b
a.b.c
Technically speaking, the last two examples are just single channels without any wildcards, but you can subscribe to any of the above forms.

Invalid wildcard channel names:

* - can not wildcard at the top level to subscribe to all channels
.* - can not start with a .
a.*.b - * must be at the end
a. - the . must be followed by a * when it is at the end of the name
a* - * must always be preceded with a .
a*b - * must always be preceded with a . and .* must always be at the end
NOTE: The above invalid channel names will actually succeed if you attempt to subscribe to them. They will even succeed when you publish to them. But they will not operate as literal channel names and not as wildcard channels. So it is highly recommended that you do not use the invalid forms so as not to confuse the intent of the channel names with wildcard behaviors.

Wildcard Channel Publish Errors

As stated above, there are valid wildcard channel names and invalid wildcard channel names and even the invalid channel names can be successfully subscribed to without error and published to and subscribes to those invalid channel names will succeed. But it only works as a single, literal channel name and with wildcard behaviors.

The one exception to this rule is channels with more than two . characters. If you attempt subscribe to a channel with more than two . characters (more than three segments) it will succeed, but you will not be able to publish to those channels.

a.b.c.d - too many segments
a.b.c.* - too many segments
If you do attempt to publish to channel names with more than three segments (more than two . delimiters), then you will receive a 400 INVALID error response.

Once enabled, developers MUST use .* to denote a wildcard subscription. Implicitly, a * at the end of channel names will NOT get translated to .* and will result in a subscribe error.

## Channel Groups

https://docs.google.com/document/d/1ogsNR20aCGl0ZFX67K1FeeVT7cFyx0XgQiWs0YYreBM/edit

Channel Groups allows PubNub developers to bundle thousands of channels into a group that can be identified by name. These Channel Groups can then be subscribed to, receiving data from the many backend-channels the channel group contains.

any keys created does not have a limit on the number of channel groups that can be created

Subscribe to a channel group the same way as a single channel

Each client connection (instance of the PubNub object) can subscribe to a total of 10 channel groups. 

Channel Groups is a new feature that is part of the Stream Controller add-on. Channel groups is a new way to subscribe to multiple channels with a single connection (multiplexing). You can still use multiplexing but you may know that it is limited to about 100 channels per connection.

With channel groups, you can add up to 2000 channels to a single channel group and you can subscribe to a total of 10 channel groups for a grand total of 20,000 channels.

The list of channels in a channel group is maintained on the server instead of the client and channels can be added or removed by the client or the server on all of the clients' behalf (all clients that have subscribed to the channel group).

When building with channel-groups, you may create an unlimited number of these uniquely named channel groups, each with up to 2000 channels in them. Up to 10 channel groups may be subscribed to per PubNub instance. 

A Channel Group can be visible by multiple users, just like any channel.



Removing the last channel from a channel group will also result in a 400 response code.


Channel groups take multiplexing to the next level by providing a more elegant mechanism for centrally managing the channels you subscribe to, and provides much larger channel limits. With standard multiplexing, the number of channels is limited to 50, but we recommend keeping the number of multiplexed channels to less than 10. If you will be more commonly supporting greater than 10 channel subscriptions per client connection, you should strongly consider using channel groups. 

Channel Groups are, simply, groups of channels that can all be subscribed to with a single call. 
The channel limit per channel group is 2000, and each client connection can subscribe to 10 total channel groups for a total of 20,000 channels! Now, this may not be the most common requirement, but it is useful for the Facebook or Twitter design patterns (friends & followers). You can imagine a channel group with the private channel of each of your friends or the users you follow so that you receive all the messages published by them.

### Subscribing to a Channel Group
As with single channels, channel groups can have multiple subscribers. You can create, for example, a shared channel group called sports that represents all of the sports channels: lacrosse, football, soccer, basketball. Anyone that subscribes to the sports channel group will instantly be subscribed to all of the channels in that group. There’s no need to subscribe to each channel of that channel group explicitly for every end user.

And even better, your server manages the channels that are in a channel group. This is where you can automate and securely control which channels each end user is ultimately subscribed to. If a new sports channel is added to your service’s portfolio, you can just add it to the sports channel group from your server. All end users subscribed to that channel group will now get messages for that newly added sports channel. 


Make sure the channel group has at least one channel added to it before subscribing to the channel.

Subscribing to a channel group with no channels will result in a 400 response code.

### Unsubscribing to a Channel Group
https://docs.google.com/document/d/1svgyfB2IKWaiCIsRWiKWIq9WZAxnahuDg5-HO4aZGcg/edit#heading=h.8s9ojl56vezx

### Creating a Channel Group
Simply add a first channel to a channel group.

### Adding and Removing a Channel from a Channel Group

### Deleting a Channel Group


# Dumbing the queue








HTTP Streaming is a similar technique but instead of closing the connection after an update is received the connection is maintained. This is a truly persistent connection that will only drop due to network problems or through user action e.g. navigating away from a web page. HTTP Streaming appears to be a much better approach for delivering a true real-time web experience so why would anybody choose to use long-polling?

PubNub is also supporting the full RFC 6455 Support for [PubNub WebSocket](https://github.com/pubnub/pubnub-api/tree/master/websocket). PubNub WebSockets enables any browser (modern or not) to support the HTML5 WebSocket standard APIs. Use the WebSocket Client Directly in your browser. 

https://www.pubnub.com/blog/2013-09-20-how-pubnub-takes-websockets-to-the-next-level/