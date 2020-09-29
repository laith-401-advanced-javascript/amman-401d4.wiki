# welcome to read 19 


Message Queues
Sockets have traditionally been the solution around which most real-time chat systems are architected, providing a bi-directional communication channel between a client and a server.

Within each Namespace, you can define arbitrary channels called “Rooms” that sockets can join and leave.

## What is a message (Links to an external site.)

is a package of information, categorized by :

queue –> Which general bucket does this message belong for example “Database Events”, “Filesystem Events”
event –> What event has happened like “delete, add, update, connection lost, error”, etc.
payload –> data associated with the event like “record id, record information, error text”, etc.

## Real Time vs Queued Messaging (Links to an external site.)

messages are simply brokered by the server.
They come in, are processed and are immediately broadcast out to subscribers.
Should a subscriber at any point lose connection with the server,
any messages broadcast by the server will clearly be missed by the client. These are known as “Real Time” messaging systems.

## Socket.io Namespaces (Links to an external site.)

Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

This is a useful feature to minimize the number of resources (TCP connections) and at the same time separate concerns within your application by introducing separation between communication channels.