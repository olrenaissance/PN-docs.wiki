Keeping your messages under 1.5KB in size will allow them to fit into a single TCP packet and will be delivered to PubNub instantaneously. This way you can optimize your message delivery. It cannot go any faster.

# Publish rate
Currently there is no limitation as how many messages a second a single client or all your clients can publish. 

Yes, you read it correctly, you can send as many messages per second to PubNub. And if you do not trust us, go ahead and try us, we are not afraid ! :) But be careful that might turn into an expensive experiment. 

The recommendation is more like 10 to 12 per second per channel (upper end before you potentially have a missed messages scenario). There isn’t actually a publish rate limit but rather, there is a practical subscriber limitation.

PubNub will handle as many messages as you through at it but typically subscribers can’t keep up. Because of this practical limitation, the size of our in-memory channel message queues (on the server side) are 100 messages. As messages are published they are sent to subscribers and added to this queue. As more messages come, older messages are pushed off the end of the queue. So if you publish 100 messages followed by another 100 a second later, the subscriber(s) will not be able to consume them fast enough and will miss messages. So you kind of get the effect you are asking for but it is not predictable or configurable.

# Error codes

It is the application's responsibility to verify that message sizes are kept below the 32 KB size limit. We recommend to keep message sizes well below this limit to ensure sufficient headroom, since messages are URL-encoded prior to delivery. 

When messages are sent successfully, the following JSON structure is returned: 

     [code, message, timestamp]
     [1,"Sent","13524237026825686"]

Similarly, when messages are rejected by PubNub, the message is deleted by PubNub and the following JSON structure is returned:

     [code, message, timestamp]
     [0,"Message Too Large","13524237335750949"]

# Protocol supported
Currently PubNub supports HTTP / HTTPS only. We might consider supporting additional protocols such as MQTT or CoAP in the future.

# Publishing to channels

### Single channels

What happens to messages published to a channel when no subscriber is listening on that channel?

Messages published to a channel with no subscriber listening get put in a cache, retaining up to the most recent 100 messages. 

### Single channels with "structure"
Instead of naming all your channels with a single string (channelA, channelB, etc), it might be a good design patter to introduce a pattern in your channel names. 

We recommend to use "." to create a hierarchy in your channels. Currently PubNub accepts up to two "." per channel, so that you can create a hierarchy that is 3 level deep (such as: foo.bar.boo).

For example, you can name your channels as follows. 

     app.region1.david

     app.region1.mary

     app.region2.paul

This can be very handy when your clients need to subscribe to some of your channels, but not all of them.

### Channel groups
You can only publish to a specific channel. Channel groups are only used for subscription to multiple channels.
