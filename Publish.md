It is the application's responsibility to verify that message sizes are kept below the 32 KB size limit. We recommend to keep message sizes well below this limit to ensure sufficient headroom, since messages are URL-encoded prior to delivery. 

When messages are sent successfully, the following JSON structure is returned: 

     [1,"Sent","13524237026825686"]

Similarly, when messages are rejected by PubNub, the message is deleted by PubNub and the following JSON structure is returned:

     [0,"message deleted",...]

PubNub service includes an auto-reconnect message catch up mechanism to ensure that published messages are not lost.
A subscribed client that experiences a network disconnect (e.g. a mobile device losing signal or switching from 3G to/from WiFi), is automatically reconnected to PubNub. Any messages published during the period of disconnect are delivered instantly to the subscribed client. 

The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded.
It is necessary to prevent yourself from getting a "Message Too Large" gateway response by ensuring you are not going to be sending too large of payloads on a per-message basis.

Keeping your messages < 1.5KB in size will allow them to fit into a single TCP packet!