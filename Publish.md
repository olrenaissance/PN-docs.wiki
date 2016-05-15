
# Communication protocols
At the core, PubNub is communication protocol agnostic. PubNub can provide the same latency and reliability for pub/sub communication over its network irrespective of the communication protocol used to publish and receives messages.

Currently PubNub primarily supports HTTP and HTTPS as the core application level protocol, and any call to PubNub to publish or subscribe to PubNub is performed over PubNub REST API.

In the future, we might consider supporting additional protocols such as MQTT or CoAP in the future. Contact our support team if you have any specific request. 

Also, on the subscribe side, messages are pushed to clients using the long-polling mechanism implemented over HTTP or HTTPS.
But we have developed a wrapper that you can implement on your client to communicate with PubNub if your client uses natively Websocket.
  
Messages published to PubNub must be in a serialized format (e.g. JSON, Protocol Buffer, YAML, XML, etc.).
All Responses from PubNub are encoded in JSON.
 
# Publishing messages to PubNub

## Publishing to a channel

     GET method
     /publish/{pub_key}/{sub_key}/0/{channel}/{callback}/{payload}{?store}

### Parameters

* Publish key - A publish key as provided in your PubNub account. Learn more about PubNub Keyset.
* Subscribe key - A Subscribe key associated to the Publish key.
* Channel name - The name of the channel the message is published to. Channels are transient and only certain characters for names are allowed 
* Message - The application message. The maximum length is 32 KB.
* Store flag (optional) - A flag which, when set to true, prevents the message from being stored in PubNub when Presence is enabled. 
* Auth key (optional) - The Auth key authorizing to publish on the channel, when Access Manager is enabled. 

### Responses
PubNub returns a response with an HTTP Status Code. The response is encoded in JSON.

The most common codes include:
* 200 – The call was successful. Refer to the detail usage by operation for more information on parsing the response.
* 400 - The call was unsuccessful. At least one PubNub feature is not enabled for this Keyset. 
* 403 – The call was unsuccessful, due to an issue with the Access Manager feature. Try again, without an auth URL parameter, or with a different auth URL parameter.

The response is structured as a three-element array
     [code, description, time token]
* Array Element 0 - Integer – 1 or 0, where 1 is success, and 0 is error.
* Array Element 1 - String – Description of the success or error, if available.
* Array Element 2 - String – A Timetoken to characterize the PubNub time that PubNub accepted the Publish operation expressed as a Timetoken, on success only, otherwise Null.

For example, a sample response from server [1,"Sent","14375189629170609"] contains the following fields:
* The first element is an integer of value 1 representing success.
* The second element is a string description of the success, which for 200 response codes will always be “Sent”.
* The third element is the string Timetoken.

Another sample response [0,"Message Too Large","13524237335750949"] that indicates that a message was rejected by PubNub, the message is deleted by PubNub and the following JSON structure is returned:
     [code, message, timestamp]
     

### Lifetime of a message in PubNub
When PubNub does not acknowledge that the message was successfully published (any other response code than 200), it is deleted from PubNub.

When a message is successfully published to PubNub (200 response code), it is immediately delivered to all the subscribers of the channel and deleted from PubNub. 

If a channel or a channel group does not currently have any subscriber, the message is put in a cache and is retained as long as it is among the most recent 100 messages published to this channel for a maximum duration of 5 minutes. After that the message is deleted from PubNub.

To retain messages for a longer period of time in PubNub, you can subscribe to the Presence feature.

WHEN MULTIPLEXED OR CHANNEL GROUPS - limit is 100 across all


## Publishing to multiple channels
A message can only be published on one single channel at a time. If you want to publish the same message on different channels you need to make several publish calls to PubNub. Hence, you cannot publish to multiplexed channels using the PubNub publish call method.

Similarly, channel groups are only available for clients that need to subscribe to multiple channels.

# Messages

PubNub messages are packets of data that can contain any JSON serializable data, including: {Objects}, [Arrays], Numbers, and "Strings." String content can include any UTF-8 character, single-byte and multi-byte. Our maximum size for any single message is 32 kb. 

The message doesn’t have to be formatted in JSON, but we recommend it, depending on which platform you’re on. It can be any object, as long as it’s serializable. Essentially, most people use JSON, and what is in that set of formatted data is up to you- those keys and values. 



It is the application's responsibility to verify that message sizes are kept below the 32 KB size limit. We recommend to keep message sizes well below this limit to ensure sufficient headroom, since messages are URL-encoded prior to delivery. 

It’s crucial that you do NOT stringify your JSON. PubNub will always escape, and unescape, for you. Simply publish your data as-is, and we take care of the rest.

Keeping your messages under 1.5KB in size will allow them to fit into a single TCP packet and will be delivered to PubNub instantaneously. This way you can optimize your message delivery. It cannot go any faster.

## PubSub v1
The current, first generation PubNub publish/subscribe API is a REST API for handling arbitrary JSON-compliant payloads. While the API specifies the needed request parameters, it does not require a specific message layout.

## PubSub v2
For the next-gen publish/subscribe infrastructure it will be desirable to pass meta-data with the user-supplied pure payload. The V2 pub-sub API will require a minimal envelope per message. Some API functions will also require a minimal transactional envelope.

https://github.com/pubnub/pubnub-docs/blob/master/components/pubsub/design/v2-messages.asciidoc
https://github.com/pubnub/pubnub-docs/blob/master/components/pubsub/design/v2_pubsub.asciidoc


# Channels

Channels are unique within a set of keys (the publish and subscribe keys). So channel blue for one set of pub/sub keys is not the same as a channel by the same name under a different key set. So you can’t publish a message on a channel under one key set and receive that message on that channel under another key set. To put it another way, a key set defines a namespace for channels.

Channels are very lightweight and flexible. If you are familiar with common message queue servers like RabbitMQ or ActiveMQ, you might know that you have to declare topics, subjects, and queues for channels before you use them, or you might have to initialize queues with certain properties to tailor how it works. With PubNub, channels exist merely by using them. Just publish or subscribe to a channel name and nothing more.

And, use as many channels as your app requires. There is no additional charge for the number of channels you use. But, you should use them in a way that makes the most sense for your use case. We will be discussing different use cases that leverage channels for different purposes.

And finally, a channel is just a channel. What you use it for is completely up to your application’s requirements. For example, a channel might be used for 1 to 1 private chat, many to many group chat, 1 to many broadcasting, or many to 1 fan-in data collection. And a channel that is being used for private chat can suddenly be used for group chat. It is just up to you to allow more users to start subscribing and publishing to that channel. So channels are just blank communication devices for which you determine the actual usage.

## Channel names
PubNub has very flexible naming conventions for channels. Channel names just have to be UTF-8 compatible. The only characters that are not valid to be used in a channel name are:

* comma - ","
* colon - ":"
* period - "."
* asterisk - "*"
* slash - "/"
* backslash - "\"
* non-printable ASCII control characters, and
* Unicode zero

## Create hierarchies for your channels

Instead of naming all your channels with a single string (channelA, channelB, etc), it might be a good design patter to introduce hierarchies in your channels. 

We recommend to use "." to create a hierarchy in your channels. Currently PubNub accepts up to two "." per channel, so that you can create a hierarchy that is 3 level deep (such as: foo.bar.boo).

For example, you can name your channels as follows. 

     app.region1.david

     app.region1.mary

     app.region2.paul

This can be very handy when your clients need to subscribe to some of your channels, but not all of them.







# Publish rate
Currently there is no limitation as how many messages a second a single client or all your clients can publish. 

Yes, you read it correctly, you can send as many messages per second to PubNub. And if you do not trust us, go ahead and try us, we are not afraid ! :) But be careful that might turn into an expensive experiment. 

The recommendation is more like 10 to 12 per second per channel (upper end before you potentially have a missed messages scenario). There isn’t actually a publish rate limit but rather, there is a practical subscriber limitation.

PubNub will handle as many messages as you through at it but typically subscribers can’t keep up. Because of this practical limitation, the size of our in-memory channel message queues (on the server side) are 100 messages. As messages are published they are sent to subscribers and added to this queue. As more messages come, older messages are pushed off the end of the queue. So if you publish 100 messages followed by another 100 a second later, the subscriber(s) will not be able to consume them fast enough and will miss messages. So you kind of get the effect you are asking for but it is not predictable or configurable.








