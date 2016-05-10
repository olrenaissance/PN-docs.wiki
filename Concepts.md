# Message
Messages exceeding the 32 KB size limit will not be delivered by PubNub and an error JSON structure (code, message and timestamp) such as [0,"Message Too Large","13524237335750949"] is returned.
It is the application's responsibility to verify that message sizes are kept below the preset size limit. We recommend to keep message sizes well below the set limit to ensure sufficient headroom since messages are URL-encoded prior to delivery. Messages sent successfully also return a JSON structure, such as [1,"Sent","13524237026825686"].
PubNub service includes an auto-reconnect message catch up mechanism to ensure that published messages are not lost.
A subscribed client that experiences a network disconnect (e.g. a mobile device losing signal or switching from 3G to/from WiFi), is automatically reconnected to PubNub servers. Any messages published during the period of disconnect are delivered instantly to the subscribed client. 
The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded.
It is necessary to prevent yourself from getting a "Message Too Large" gateway response by ensuring you aren't going to be sending too large of payloads on a per-message basis.
 




# Channel
Channels are an abstraction, similar to "chat rooms". Any message sent using PubNub, will be over a channel. A message consists of a channel, and its associated data payload. A publishing client publishes messages to a given channel, and a subscribing client receives only the messages associated with the channels it has subscribed to.
There is no limit (or additional cost) that is associated to the number of channels your application is using. 
Channels are transient resources created instantly upon publishing a message to an arbitrary channel name.
Channel names are UTF-8 compatible. The only characters that are not valid to be used in a channel name are:
comma ,
colon :
period .
astrick *
slash /
backslash: \
non-printable ASCII control characters
Unicode zero





# Publish and Subscribe API Keys



# UUID

# App

# Account