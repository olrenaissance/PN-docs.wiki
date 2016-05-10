## Message
A message in PubNub is a data payload and the channel it is published to in PubNub. It can contain any serialized JSON data (including Booleans, Strings, Numbers, Arrays, and Objects).

A publishing client publishes messages to a given channel, and a subscribing client receives only the messages associated with the channels it has subscribed to.

PubNub messages must have a maximum size of 32 KB. This includes both the data payload and the channel. The message size is calculated after all URL encoding and JSON serialization has occurred. Depending on your data, this could add > 4X the original message size.

When a messages exceeds the 32 KB size limit, it is rejected by PubNub and an error JSON structure (code, message and timestamp) is returned, such as 

     [0,"Message Too Large","13524237335750949"]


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