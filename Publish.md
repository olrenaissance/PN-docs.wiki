
It is the application's responsibility to verify that message sizes are kept below the preset size limit. We recommend to keep message sizes well below the set limit to ensure sufficient headroom since messages are URL-encoded prior to delivery. Messages sent successfully also return a JSON structure, such as [1,"Sent","13524237026825686"].
PubNub service includes an auto-reconnect message catch up mechanism to ensure that published messages are not lost.
A subscribed client that experiences a network disconnect (e.g. a mobile device losing signal or switching from 3G to/from WiFi), is automatically reconnected to PubNub servers. Any messages published during the period of disconnect are delivered instantly to the subscribed client. 
The default message queue (FIFO) size is 100 messages. Consequently, publishing past 100 messages inevitably results in older messages overflowing the queue and getting discarded.
It is necessary to prevent yourself from getting a "Message Too Large" gateway response by ensuring you aren't going to be sending too large of payloads on a per-message basis.
Keeping your messages < 1.5KB in size will allow them to fit into a single TCP packet!