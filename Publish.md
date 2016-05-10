Keeping your messages under 1.5KB in size will allow them to fit into a single TCP packet and will be delivered to PubNub instantaneously. This way you can optimize your message delivery. It cannot go any faster.

# Publish rate
Currently there is no limitation as how many messages a second a single client or all your clients can publish. 

Yes, you read it correctly, you can send as many messages per second to PubNub. And if you do not trust us, go ahead and try us, we are not afraid ! :) But be careful that might turn into an expensive experiment. 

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


