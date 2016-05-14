PubNub allows data messages to be exchanged between a publishing client and a subscribing client. When a subscribing client wants to receive messages, it simply subscribes to a PubNub channel. Then, as soon as a publishing client sends a message through PubNub, the message is pushed and delivered to all the clients that have subscribed to the channel. Irrespective of where clients are located around the world, this occurs in (way) less than 250 ms.

Obviously, a client can play the roles of a publishing and of a subscribing client alternatively or simultaneously.

Is there a limit to the number of client connections my application can have? No limit

The implementation of PubNub relies on a very small number of key concepts. 

# Message
In PubNub, a message is comprised of a data payload and the name of the channel it is published to. It can contain any native types (Booleans, Strings, Numbers, Arrays) or Objects.
To be published to PubNub, it has to be in a [serialized format](https://en.wikipedia.org/wiki/Comparison_of_data_serialization_formats) (e.g. JSON, Protocol Buffer, YAML, XML, etc.).


PubNub messages must have a maximum size of 32 KB. This includes both the data payload and the channel. The message size is calculated after all URL encoding and JSON serialization has occurred. Depending on your data, this could add > 4X the original message size.

When a messages exceeds the 32 KB size limit, it is rejected by PubNub and an error JSON structure  is returned, such as 

     [code, message, timestamp]
     [0,"Message Too Large","13524237335750949"]

I'd like to understand how PubNub counts messages. If I publish a single message to 10,000 connected subscribers, do you count it as 1 message or 10,000 messages?

PubNub counts both published and subscribed (sent and received) messages. In this example, the total would be counted as 10,001 messages.

Other APIs that increment the message count are:

* History - one for each message fetched
* Missed message catchup - one for each message fetched
* Presence - one for each message sent (join, leave, timeout, state-change) and received (same scenario as publish/subscribe)
* Mobile push notification - each push notification that is delivered is counted (unsuccessful attempts to deliver a push message are not counted)


# Channel
A channel is a logical connection between publishing and subscribing clients. Any message sent using PubNub will be over a channel. You can think about it as something similar to a chat room. 
As such, there is no distinction in PubNub between public, or private channel. 


### Creating and deleting a channel
Channels are transient resources in PubNub’s Data Stream Network. They are created instantly upon publishing a message to an arbitrary channel name. They cease to exist when no device is publishing data to that channel.
In other words, there is no method or command required to create, instantiate or delete a channel. Just give it a name and start publishing to it.
Similarly, there is no limitation as how many channels you can create. Your application can use a single or millions of channels. 

### Naming a channel
PubNub has very flexible naming conventions for channels. Channel names just have to be UTF-8 compatible. The only characters that are not valid to be used in a channel name are:
* comma - ","
* colon -  ":"
* period -  "."
* asterisk - "*"
* slash - "/"
* backslash -  "\"
* non-printable ASCII control characters, and
* Unicode zero

# Publish and Subscribe API Keys
In order for clients to publish and subscribe in PubNub, they need to pass an API key when calling PubNub. PubNub has defined two types of API keys: Publish and Subscribe Keys. 

A Publish Key is associated to a Subscribe Key. Together they form a Keyset. 

When publishing a message to a channel, the publishing application passes a Publish key. Only subscribing applications providing the Subscribe key associated to the Publish key will be able to receive the messages from the channel.

Publishing and Subscribing Keys are generated and managed by PubNub. You can create and use as many Publishing and Subscribing Keys as you need.

Using different Keysets in your application allows you to segregate data in the application and make sure that a subscribing client will only get messages it is supposed to.

The same publish & subscribe keys can be used when you upgrade / downgrade your PubNub plan.



# UUID 
UUIDs (Universally Unique Identifier) are used to identify clients in PubNub. 

A UUID is simply a 128-bit value. Unlike channel, special characters, unicode zero, or ASCII control characters are allowed. 

To make proper use of UUIDs in your application, UUIDs should be unique. However, PubNub does not provide any mechanism to ensure a UUID is unique within your Keyset space. 


# App


# Account
When you sign up for PubNub, an account is automatically created for you. Your account is accessible through the PubNub portal (https://admin.pubnub.com).

When you'll start developing with PubNub, an initial pair is automatically generated at the time of sign-up. Additional key pairs can be generated by a PubNub user manually from his account. All key pairs are listed in the user account. 

PubNub Publish and Subscribe keys are unique to a User account and 