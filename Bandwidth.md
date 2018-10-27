There are some very important optimizations when it comes to bandwidth done in Mirror.

## Channels
There was a bug in HLAPI that caused syncvar to be sent to every channel when they changed.  If you had 10 channels,  then all the variables would be sent 10 times during the same frame,  all as different packages.

## SyncLists
HLAPI SyncLists sent a message for every change immediately.   They did not respect the SyncInterval. If you add 10 items to a list,  it means sending 10 messages.

In Mirror SyncList were redesigned.  The lists queue up their changes,  and the changes are sent as part of the syncvar synchronization.  If you add 10 items,  then only 1 message is sent with all changes according to the next SyncInterval.

Benchmarks soon