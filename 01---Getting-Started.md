PubNub provides an implementation of the Publish Subscribe paradigm.

A client publishes messages to PubNub and the messages are pushed to a single or a very large number of clients that have subscribed.

A client can both publish and subscribe to messages, alternatively or simultaneously, or can have a more specialized role as a publisher or a subscriber only.

Obviously, a client can play the roles of a publishing and of a subscribing client alternatively or simultaneously.

# More than a proxy server, A Data Stream Network

Now, a large number of open source (e.g. [socket.io](http://socket.io/)) or commercial (XX) also implement Pub/Sub.
But PubNub (to the best of our knowledge) is unique in that it provides an entire NETWORK that follows the Pub/Sub paradigm and designed to operate at internet-scale and support commercial solutions requesting low-latency communication between clients.

The PubNub Data Stream Network provides the backbone platform that allows solution providers to easily, flexibly, and at limited cost support real-time data in their applications. Our technology does the heavy lifting to enable data stream ingestion, replication and storage, security, and data delivery. When using PubNub, developers can with just a few lines of code exchange data streams in real-time between the distributed endpoints of their applications. They can focus on making great applications, rather than data plumbing.

With over 70 SDKs for every platform, 250ms worldwide data transfer times, and scalability for hundreds of millions of devices, PubNub’s unique infrastructure provides the ability to easily connect and operate world-class real-time web, mobile, or IoT applications. 


# Features of the Data Stream Network

The core of the Data Stream Network is the Pub/Sub infrastructure. But applications that request more than a communication infrastructure can leverage a set of features:
* Access Manager
* History
* Presence
* Push Notification

# Key concepts

* API Keys
* Channels
* Messages
