PubNub allows data messages to be exchanged between a publishing client and a subscribing client. When a subscribing client wants to receive messages, it simply subscribes to a PubNub channel. Then, as soon as a publishing client sends a message through PubNub, the message is pushed and delivered to all the clients that have subscribed to the channel. Irrespective of where clients are located around the world, this occurs in less than 250 ms.

Obviously, a client can play the roles of a publishing and of a subscribing client alternatively or simultaneously.


The implementation of PubNub relies on a very small number of key concepts. 

## Message
In PubNub, a message is comprised of a data payload and the name of the channel it is published to. It is expressed in JSON format, and before it is serialized in JSON, it can contain any native types (Booleans, Strings, Numbers, Arrays) or Objects.


PubNub messages must have a maximum size of 32 KB. This includes both the data payload and the channel. The message size is calculated after all URL encoding and JSON serialization has occurred. Depending on your data, this could add > 4X the original message size.

When a messages exceeds the 32 KB size limit, it is rejected by PubNub and an error JSON structure  is returned, such as 

     [code, message and timestamp]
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