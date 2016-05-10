Keeping your messages < 1.5KB in size will allow them to fit into a single TCP packet!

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


