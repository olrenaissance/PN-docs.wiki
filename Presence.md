PubNub's Channel Presence empowers your applications to Track online and offline status of clients in realtime.

Channel presence adds awareness among channel subscribers so that they know who else is there. And channel subscribers can get notified every time a new subscriber joins and leaves by implementing the presence callback.

Presence events are always tied to a specific device, and that specific device is identified via the PubNub UUID.

Presence provides authoritative information on:
* when a subscribing client is subscribing (join) or unsubscribing (leave) a channel
* who, and how many, clients are subscribed to a particular channel
* which channel(s) a client is subscribed to
* associated application-specific state information for these subscribing clients. Depending on the application logic, this can be lat/long, typing status, etc.

By default, a user may trigger the following presence events against the channels he is subscribed to:
* join - A user subscribes to channel
* leave - A user unsubscribes from channel
* timeout - A user unexpectedly loses connection from a channel (device power off, network interruption, etc)


Also useful to detect dropped connection

# Enabling Presence
Presence can be enabled per key in your account dashboard. If presence is not enabled, an error message presence is not enabled for this subscribe key will be encountered when your app attempts to use a presence API.
Presence is configured on a per key basis for all channels subscribed by clients in conjunction with that sub-key.

# UUID
UUID’s should be unique among clients (or users) and should not be re-used.
Application-generated Token ID

To track unique clients, include a UUID with each subscribe request from a client (and cache it so it's consistent upon reconnects).
by default, generate a unique static UUID when instantiated. This is called the sessionUUID which is set by the Pubnub.uuid() method at instantiation. Subscribers append a URL parameter of ?uuid=SESSION_UUID, where SESSION_UUID is the instance's sessionUUID. PubNub associates the subscriber connection with that UUID.

In JavaScript, you can specify the UUID when initializing PUBNUB (either using PUBNUB.init() or a <div> tag). If you do not define the UUID, it will be generated automatically for you (according to uuid4 spec) and stored in either local storage or a cookie as the browser allows. If you are making your own RESTful subscribe call, you will need to append ?uuid=FOO URL parameter to the call, as explained above.

The sessionUUID can be any ASCII value. It does not have to follow the character pattern/rfc of a real UUID. PubNub accepts any ASCII string as a valid UUID value. More complicated UUIDs than a straight up ASCII value can be JSON-serialized then Base64-encoded. In summary, you can override sessionUUID values with your own and as long as they consist of ASCII characters, they can be used for channel presence functionality.

Note that when a client makes a here_now or presence call, the UUID is not required in the query. These calls only retrieve occupancy/uuid info. On a per-channel basis, the UUIDs retrieved by presence or here_now callbacks are the same UUIDs registered during subscribe calls.

How do I generate and re-use the same UUID for each launch of my application?

The API for UUID storage will vary per SDK (iOS, Android, server side SDKs, etc.), but the generic algorithm remains the same:

Retrieve the UUID value from device's local storage
if UUID value exists, skip to step 2
else UUID does not exist yet (first init)
generate a new UUID
save UUID to local device's storage (user profile, user defaults, etc)
init PubNub instance and set the UUID



# Join event
A join event is fired when a user first subscribes to a channel.

If I subscribe a second time to the same channel with the same UUID, does the join event trigger again?

No, if PubNub recognizes that a UUID is present on a channel, it will not generate a second join event.

Does a subscribe call generate an instant join event?

No, there can be up to a 1-2 second delay between a subscribe call and the corresponding join event on the presence channel. But it is often triggered less than 1 second.

# Leave event
A leave event is fired when the user cleanly exits (unsubscribes) from the channel.

Does a leave event trigger when a client disconnects from a channel?

Not necessarily, since PubNub detects a leave event when an outstanding http request is closed (i.e. not when a connection is closed). To ensure a leave event triggers, the client can issue a new subscribe request just prior to disconnecting from the channel. In general, join and leave events work as follows:

A join event triggers when the first subscribe http request completes (typically with timetoken 0) which returns immediately with the current timetoken.  Subscribing with timetoken > 1000 will block until the first message is received on that channel and then the join event triggers.
PubNub servers don't always notice a network loss or other non-graceful disconnects, hence no leave event is fired. Instead, a timeout event is fired after the 320 second period is elapsed.

# Time out event
A timeout event is fired when a connection to a channel is severed and the subscriber has not been seen in 320 seconds (just over 5 minutes). This timeout interval can be customized using the heartbeat and heartbeat interval settings (SDK v3.6 or later).

Note that sometimes connections are not closed cleanly, especially if there are internet connectivity issues when the browser or app is closed. In such cases, the subscription will time out within approximately 5 minutes and a timeout event will be fired instead of a leave event. And depending on the browser, closing a tab (rather than the browser) may not necessarily cause the user to unsubscribe from the channel and the connection is left open, until it times out.

The default value for timeout is 320 seconds. Can the timeout period for presence be adjusted at account level, per key or per channel????

There is client specific support for custom timeout configuration. You can set the heartbeat and the heartbeat interval when the client/device instantiates the PubNub object.

# Subscribe connection cycle
To better understand presence events, the connection cycle must first be understood. When a client subscribes it connects to the server with a UUID parameter which uniquely identifies it. For example, the HTTP URL request of a client subscribing with UUID 123-456  may look like this:

http://pubsub.pubnub.com/subscribe/demo/my_channel/0/123456789?uuid=123-456

Picture here:
https://www.pubnub.com/knowledge-base/discussion/308/what-is-the-subscribe-cycle

When the initial subscribe request is made, the server will detect the provided UUID parameter value and fire a join event for this UUID. Once connected, there are three circumstances under which the client will disconnect:

Explicit disconnect, server-induced, occurring after message push or 320-second server timeout. The client, upon receiving new message, will be disconnected by the server. The client will then reconnect with the current timetoken (part of the received message payload) and await the next series of messages. If no messages were received during a 320-second waiting period the server will tear down the connection automatically. The client is expected to reconnect again with the previously used timetoken. No Presence events are fired, as the client reconnects quickly after either a server timeout occurs or after successfully receiving a message from the server.

Failure to reconnect after a server timeout or message receipt. The client knows to resubscribe to the channel and reconnect when either a server timeout occurs, or when a message is received.
A timeout event triggers when the client does not reconnect after a server-induced disconnect.

Explicit disconnect upon either a graceful client disconnect (programmatically) or due to network loss. In this scenario, the client disconnects before the 320 second server timeout AND before a message was received. The leave event triggers in this scenario as the client has initiated a disconnect (graceful or not).

# Configuring channel presence feature
currently in the portal only

The following options can be configured via the account portal (at the moment, this is done manually):

presence_announce_max : maximum channel occupancy above which it switches to interval announcements
presence_interval : When in interval announce mode, the number of seconds between announcements

## Presence Announce Max Property
There is a configurable property, Presence Announce Max, in the Presence panel in your account dashboard. This property is the occupancy threshold at which join, leave and timeout events are no longer fired as users subscribe and unsubscribe (or timeout) from channels. Instead, an occupancy count is sent every 10 seconds (the default setting for the Presence Interval property, which is also configurable in the Presence add-on panel in your account dashboard). However, if state is changed (via the state API), then a state-change event will ALWAYS be fired, regardless of this property's value and the current occupancy.

## Presence interval


# State-change event
A state-change event will be fired anytime the state is changed using the state API (function signature varies by SDK). A state-change event is not fired when a user subscribes with state being passed in as a parameter of the subscribe call, rather, the state is passed along as part of the join event payload

In addition to the default presence events of join, leave and timeout, the developer may add custom state attributes, which when modified, emit state-change events.

For example, assuming we have a device set to UUID = Stephen, when a user begins typing, you could locally set an isTyping attribute to YES. This would result in a presence event of isTyping : YES for user Stephen. Upon pausing, you could set the same attribute to NO, resulting in a presence event of isTyping : NO for user Stephen.

# Active and inactive
When a channel occupancy goes from 0 to 1, it is active and when it goes from 1 to 0, it is inactive.

# Here Now
In addition to receiving default and custom presence events in realtime, PubNub provides the following APIs to pull specific presence details on-demand:
Here Now - who, and how many, users are subscribed to a particular channel

# Where Now
Where Now - which channel(s) an individual user is subscribed to

#Subscribing to Presence channels
Subscribe to the presence channel by appending -pnpres suffix to your channel name. On this channel you will receive the following types of message events: join, leave, timeout & state-change.

Multiplexing works across presence channels just like any other channel.



#Presence webhook
Presence Webhooks provide a means for your server to be notified whenever presence events occur on any channel for your keys. This provides an easy to scale solution for your server side application to monitor the presence events.
https://www.pubnub.com/knowledge-base/discussion/1128/can-pubnub-call-my-server-via-webhooks-when-presence-events-occur

Without Presence Webhooks, your server would have to subscribe to all the channels'  -pnpres channels, but this can be a tedious task to stay on top of if your app has thousands of channels or more. There are network, memory and CPU limitations to your server and so you will have to scale this across multiple server instances without duplicating presence channel subscriptions. This is commonly referred to as a fan-in (many publishers to one/few subscribers) design pattern.

This can be done and has been done by some PubNub customers but it is not a solution we will be laying out in this post. If you require a fan-in architecture, please contact PubNub Support to talk to 